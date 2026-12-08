# save-my-tokens

Claude Code、Codex、Antigravity（Google 的 Gemini 编程 agent，命令行叫 `agy`）每次开新会话，第一次请求都要带上内置工具说明、系统提示、skill 清单、规则文件（`CLAUDE.md` / `AGENTS.md` / `GEMINI.md`）和 MCP 工具说明。装得多了，一句「你好」就是几万 token，每开一个新会话都要重新带上。

save-my-tokens 是给这三家工具做配置体检的 skill。先跑本机脚本，量出这几万 token 怎么来的、装着的东西近 30 天用了几次；再由 agent 拿着报告逐项和你定去留，全部选完列出总清单，你确认后才备份修改。

## 快速开始

安装到 Claude Code：

```bash
git clone https://github.com/suyuan2022/save-my-tokens ~/.claude/skills/save-my-tokens
```

新开会话输入 `/save-my-tokens`（三端默认都不占平时上下文，手动点名才触发）。一次扫描会把这台机器上的 Claude Code、Codex、Antigravity 都查到，不用分别装。只用 Antigravity 的话，clone 到 `~/.gemini/config/skills/save-my-tokens`，在 Antigravity 里输入 `/save-my-tokens`。只想看报告或回滚，直接跑脚本：

```bash
# 只读扫描（本机运行，不调模型）
python3 ~/.claude/skills/save-my-tokens/scripts/slim.py scan

# 查看历次修改记录
python3 ~/.claude/skills/save-my-tokens/scripts/slim.py list

# 单独还原上次改动里的某一个文件（同批次其余改动保持不动）
python3 ~/.claude/skills/save-my-tokens/scripts/slim.py rollback --only ~/.claude/CLAUDE.md

# 整批退回最近一次改动
python3 ~/.claude/skills/save-my-tokens/scripts/slim.py rollback
```

卸载直接删 `~/.claude/skills/save-my-tokens`。

## 怎么工作

### 1. 本机脚本扫描

- **开局 token**：读 Claude Code 和 Antigravity 日志，看第一次请求实际带了多少 token 以及各块多大（实测，不是估算；自动排除敲斜杠命令启动的窗口）。
- **近 30 天用量**：读 Claude Code、Codex（含 `.jsonl.zst` 压缩旧日志）和 Antigravity 日志，统计 skill、MCP server、subagent 调用次数；Claude Code 没用过但别的工具在读的 skill 会标出。
- **规则与开关**：找规则文件重复（同会话一起加载、每次多带一遍，或不同工具各读一份、不多花钱但可能走样），查超过上限读不到的规则文件，以及写错或不生效的开关（类型不对、被环境变量覆盖、超范围、版本不支持；用户级设置里写了顶层 `effortLevel`、但近期用的模型不认它，也在这里报）。
- **逐个工具**：新开会话时发给模型的每个工具（内置的、你装的 MCP、桌面 app 自带的），说明是整份常驻还是只列名字按需加载、多大、近 30 天调了几次；延迟加载没生效时指出来。
- **会话与子代理**：统计会话长度、缓存过期整段重算次数、子代理模型，用来定自动压缩窗口等设置（含 Codex 调自动压缩线需联动调大 `model_context_window` 的判断）；子代理的缓存写入近 30 天各有多少落在 5 分钟档和 1 小时档也列出来（订阅额度内主会话的缓存留 1 小时，子代理默认只留 5 分钟，两档可以各自选），用来商量子代理的缓存要不要改成 1 小时；另列出主会话的模型把活派给了谁，哪几次派工大到像是把整件活转包了出去（子代理自己发了上百次请求）。
- **Antigravity**：按命令行、桌面 app 分开统计开局 token、各部分大小、常驻 MCP 工具与压缩情况；加载关系按 Antigravity 规则算（同层 `AGENTS.md` 与 `GEMINI.md` 两份都加载、单文件超过 24,000 字节截断、`rules/` 下未写 `trigger` 丢弃），并与会话实际加载清单互核。不用的 skill 写进 `~/.gemini/config/skills.json` 排除名单，文件不动。
- **官方审查**：查 `/doctor prompt-audit` 能不能用、卡在哪，及背后官方说明文件的本机位置。

### 2. agent 按 `SKILL.md` 逐项确认

- 商量阶段只记不改：逐块过完 Skill、工具、规则、自动压缩、缓存与子代理、开关，最后摆出完整改动总清单，得到确认后才一次备份并修改。
- 「近 30 天 0 次调用」只是候选，发版、回滚这类几个月才用一次的 skill 单独标出。
- 工具逐个确认：agent 给一张带编号的表（干什么、常驻还是按需、调用次数、建议），你按编号回，同意的才写进 `settings.json` 的 `permissions.deny`，随时拿掉。
- 整件转包先问是不是你有意交出去的。是模型自己转的，再找出是哪条规则导致的，照模板按你自己的模型和场景改派子代理的规则，给看改动，同意才改。
- 不估「省多少 token」，只报实测数。改完在同一目录、同一入口新开普通会话再量一次对比。

### 一次实测

在构造配置（318 个 skill、大规则文件）上，用真实 Claude Code 2.1.321 测过：第一次请求 85,854 → 清理后 20,383 → 回滚后 85,854 token。这是构造配置的结果，不代表实际能省多少。

## 改动、局部退回与整批回滚

- 改前把要动的路径原样存进 `~/.save-my-tokens/backups/<时间戳>/`，每次新建不覆盖旧备份，权限 `0700`（可能含凭据）。
- 改 `settings.json`、`config.toml`、`mcp_config.json` 由脚本按键写（单键或批量一次写回），改完重新解析并与改前逐项比对，确认只变了目标键才写回；agent 不读全文。
- 用几天若觉得大头顺手、只有某一两项想改回来（例如临时要用某个关掉的 skill 或想合回某段规则），新开会话敲 `/save-my-tokens` 说一声即可单独恢复那几项，其余改动不动；也可整批回滚并逐项校验 sha256。
- 文件改完后若被别人动过，回滚会停下来打印差异询问而不直接覆盖，被替换的版本另存一份。
- 不碰 `~/.claude.json`（Claude Code 随时在写的状态文件）、凭据、插件目录和终端 shell 配置文件；不硬删任何东西，不装任何 hook，不留后台进程。

## 运行要求

- Python 3.9+，只用标准库，无需第三方包（macOS 自带 `python3` 够跑扫描和改 `settings.json`）。
- 改 Codex 的 `config.toml` 需 Python 3.11+。
- 读 Codex 的 `.jsonl.zst` 旧日志需 Python 3.14+ 或系统有 `zstd` 命令；都没有时，报告写明漏了多少文件。

## Windows 说明

已在一台 Windows 11（ARM 版、简体中文、Python 3.14）上跑通扫描、备份、修改、封存、回滚，回滚后逐字节一致。不同机器环境各异，脚本在 Windows 上仍保持保守保护：

- 只读扫描照常用；`python3` 换 `python` 或 `py -3`，路径换 `%USERPROFILE%\.claude\skills\save-my-tokens`。
- 每次备份前先在系统临时目录造假配置，走一遍备份、修改、回滚并核对一致；没过就拒绝改动、只出报告。可先跑 `python scripts\slim.py selftest` 检查（不碰真实配置）。
- 搬目录（`move`）在 Windows 关闭；要备份的路径是软链或目录联接也会拒绝。
- 带 BOM、CRLF 换行的文件改完保持原样；换行混用或非 UTF-8 不改。
- 通过 `CLAUDE_CONFIG_DIR`、`CODEX_HOME` 改过的配置目录会跟着读。
- 出问题欢迎提 issue，附上 `selftest` 输出。

## 已知限制

- 开局实测 Claude Code 和 Antigravity 有，Codex 没有。分项明细依赖较新版本 Claude Code 日志（核过 2.1.321、2.1.326），旧版只出总数。
- Codex 和 Antigravity 的 skill 调用次数从「工具调用里读了某个 `SKILL.md`」推断，非官方计数。
- Antigravity 的分项明细读的是它的会话库，这个格式官方没有公开，只在命令行 1.5.17–1.5.21 和同期的桌面 app 上核过；读不出时报告会写明，只给日志里的 token 总数。项目里的 `skills.json`、所有的 `rules.json`，以及插件带进来的内容没有展开（全局 `skills.json` 的 `entries` 和 `inherits` 会展开）。
- 意思相同、措辞不同的重复规则脚本找不到，靠 agent 读文件判断。
- 报告会回显重复规则的原句。配置里键名是凭据的值（`API_KEY`、`*_TOKEN`、自定义请求头这些）、样子像凭据的片段（`KEY=值`、`Bearer …`、常见前缀的密钥、16 个字符以上字母数字混着的词）会遮掉；用大白话写在规则里、又短又不含数字的口令脚本认不出来。
- 开关清单只收了核对过官方文档的五十来个键，键名和默认值随版本变，每条附出处和核对日期。
- 同名 skill 在用户级和项目级各装一份时，日志分不出实际用哪份。
- 桌面 app 走第三方网关时工具延迟加载被关掉的判断和改法，只在 Claude Code 2.1.330 上验证过；改法要写系统目录下的托管设置，需要管理员密码，命令由你自己跑。
- 一次派工是你有意整件交出去的，还是模型自己转的，日志分不出，要 agent 问你。

## 目录与许可

```text
SKILL.md                        给 agent 看的主流程
agents/openai.yaml              让 Codex 平时不加载本 skill 描述，仅手动点名时触发
scripts/slim.py                 扫描、备份、改单个键、屏蔽工具、前后对比、局部/整批回滚
references/execute.md           确认总清单后的执行、前后对比与退回命令
references/switches.json        开关清单：默认值、说明、官方出处、核对日期
references/windows.md           在 Windows 上跑的注意事项
references/antigravity.md       Antigravity 的加载规则、能改的地方和命令，每条带出处
references/tool-search.md       工具延迟加载没生效时的判断和改法
references/subagent-rules.md    派子代理规则的模板和填法
```

MIT，见 `LICENSE`。
