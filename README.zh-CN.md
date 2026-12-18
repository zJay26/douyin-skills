<p align="right"><a href="./README.md">English</a></p>

<p align="center">
  <img src="./assets/hero-agent.svg" alt="douyin-skills：连接 Agent 与社交网络的本地执行桥梁" width="100%">
</p>

<h1 align="center">douyin-skills</h1>

<p align="center">
  面向社交网络的本地 Agent 工作流——从抖音开始。
</p>

<p align="center">
  <a href="https://github.com/zJay26/douyin-skills/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/zJay26/douyin-skills/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <a href="https://github.com/zJay26/douyin-skills/stargazers"><img src="https://img.shields.io/github/stars/zJay26/douyin-skills?style=flat-square" alt="GitHub Stars"></a>
  <a href="https://github.com/zJay26/douyin-skills/releases"><img src="https://img.shields.io/github/downloads/zJay26/douyin-skills/total?style=flat-square&amp;label=%E4%B8%8B%E8%BD%BD" alt="累计下载量"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/zJay26/douyin-skills?style=flat-square" alt="MIT License"></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent_Skills-open_format-2A9DAB?style=flat-square" alt="Agent Skills open format"></a>
  <a href="https://docs.openclaw.ai/skills"><img src="https://img.shields.io/badge/OpenClaw-ready-7C5CFC?style=flat-square" alt="OpenClaw ready"></a>
  <img src="https://img.shields.io/badge/execution-local--first-FF3B78?style=flat-square" alt="Local-first execution">
</p>

> [!IMPORTANT]
> 当前仓库真正实现的是抖音工作流。其他 Agent 客户端与其他社交平台属于可复用方向，不是已经交付的兼容能力。本项目不是抖音官方产品，也不提供批量刷量或绕过平台限制的能力。

## 这个项目为什么存在

Agent 可以规划多步骤任务，但真正进入社交网站后，还要面对持续登录状态、不断变化的页面、风控验证，以及可能产生真实后果的发布按钮。一次点击不能被轻率地等同于成功，一个无法确认的结果也不应该被 Agent 自信地汇报为已完成。

`douyin-skills` 尝试把这条边界做得更清楚：用可版本管理的 Skill 描述意图和约束，用结构化 JSON CLI 执行浏览器动作，把账号会话保留在本机 Chrome 中，并在验证页或结果不确定时停下来交给用户。

抖音是当前的落地点，也是一个足够真实的检验场景。项目并不是批量运营套件，而是先把登录、搜索、图文发布和基础互动做成小而可核对的构件。

## 当前已经能做什么

很多抖音网页操作并不复杂，但登录状态、浏览器启动、页面切换和发布复核很容易打断工作。`douyin-skills` 把这些步骤拆成 5 个可组合的 Skill，让 Agent 理解你的意图，再通过本机浏览器执行。

| 你可以直接说 | 对应能力 | 关键边界 |
| --- | --- | --- |
| “检查登录，没登录就把二维码给我” | 二维码、短信验证、多账号 | 验证由用户亲自完成 |
| “搜索周末露营，给我 5 条结果” | 关键词搜索、视频/图文详情 | 单次最多 20 条公开作品 |
| “看看抖音现在有哪些热门话题” | 公开热门话题读取 | 最多 20 条；页面结构变化会明确报告 |
| “把这些图片或视频和文案填好，先别发布” | 图文/视频上传、文案、封面或音乐、页面校验 | 发布前复核 |
| “确认无误后发布” | 显式发布确认 | 状态未知时绝不自动重试 |
| “在这条下面评论‘学到了！！’” | 单次公开评论尝试 | 区分已确认、未确认和控件不可用 |
| “收藏这条，并把链接发给我” | 点赞、收藏、分享链接 | 不批量操作，不夸大最终状态 |
| “检查运行环境，并列出可用命令” | 命令发现、只读浏览器诊断 | 默认不输出标签页标题或 URL |

核心特点：

- **普通用户先行**：安装后直接用自然语言，不需要先理解 CDP 或页面选择器。
- **Agent 可读契约**：Skill 指令和 JSON 结果可以被检查，不把关键行为藏在临时 Prompt 里。
- **本地优先**：浏览器和账号 Profile 留在本机，调试端口只监听 `127.0.0.1`。
- **安全地失败**：发布前强制校验和显式确认；验证码、风控与不确定结果都会停下来交给用户。
- **可组合**：认证、环境、发现、发布、互动各自独立，也能串成完整流程。
- **感知页面漂移**：用脱敏 fixtures 固定登录、风控、搜索、热门话题、详情和发布状态的解释方式，不保存账号数据。
- **可维护**：统一 JSON CLI、聚焦回归测试、双平台 CI、原子化 Skill 文档。

## 看一遍完整的安全流程

<p align="center">
  <img src="./assets/demo.gif" alt="隐私安全的 40 秒模拟演示：Agent 从用户意图依次经过 Skill、JSON CLI、本地 Chrome 与人工复核" width="100%">
</p>

这段 40 秒演示完全由合成数据生成：不会发起网络请求，也不包含真实抖音页面、账号、Cookie、二维码、手机号、Profile 路径或用户内容。它只展示控制流程，并刻意停在 **Prepared · not published**。它不能证明任意线上页面版本或账号已经通过端到端验证。

演示源码位于 [`assets/demo/index.html`](./assets/demo/index.html)。维护者安装 Chrome 与 FFmpeg 后可运行 `npm run render:demo` 复现 GIF。

## 3 分钟上手

### 方式一：让 OpenClaw 从 Git 安装（推荐）

```bash
openclaw skills install git:zJay26/douyin-skills@main
```

然后告诉 Agent：

> 使用 `douyin-env` 完成依赖安装和环境自检。

该安装方式与 Skill 发现规则来自 [OpenClaw 官方文档](https://docs.openclaw.ai/skills)。

### 方式二：手动安装

```bash
git clone https://github.com/zJay26/douyin-skills.git
cd douyin-skills
npm install
python scripts/cli.py doctor
```

也可以在仓库页面选择 **Code → Download ZIP**，解压完整目录后运行同样的 `npm install` 和 `doctor`。如果系统只有 `python3`，请替换示例中的 `python`。

环境就绪的判断标准是：`doctor` 返回的 JSON 中 `success` 为 `true`，且 `required_failures` 为空。

### 下载稳定版本

如需版本固定且可校验的安装包，请从 [v1.6.0 Release](https://github.com/zJay26/douyin-skills/releases/tag/v1.6.0) 下载 `douyin-skills-v1.6.0.zip` 与 `SHA256SUMS`，解压前先校验：

```bash
# Linux / macOS
sha256sum -c SHA256SUMS

# Windows PowerShell：将结果与 SHA256SUMS 对应行比较
Get-FileHash .\douyin-skills-v1.6.0.zip -Algorithm SHA256
```

这个命名 ZIP 会把完整仓库放在一个版本目录中，并包含脱敏 Demo。GitHub 自动生成的源码压缩包是另一组文件，不适用这里发布的校验值。

## 第一次使用

### 可选更新

从 v1.6.0 起，运行 `doctor` 或浏览器命令会启动隐藏的本地检查进程，默认每 **6 小时**检查正式版本。发现新版后，Agent 可根据 JSON 中的 `update_notice` 提醒你，由你决定是否更新；后台不会自行下载或安装，也不影响继续使用当前版本。

```bash
# 立即检查新版
python scripts/cli.py check-update

# 关闭／重新开启自动检查
python scripts/cli.py update-config --auto-check off
python scripts/cli.py update-config --auto-check on

# 配置更新包下载目录，支持空格和中文
python scripts/cli.py update-config --download-dir "D:/Downloads/抖音更新"

# 查看设置和上次结果（离线）
python scripts/cli.py update-status
```

默认下载到 `~/.douyin-skills/downloads/`；也可用 `--interval-hours 12` 修改检查间隔（1–168 小时）。关闭后不再自动发起请求，手动检查仍可使用。系统重启后，下次运行 `doctor` 或浏览器命令会重新启动检查进程；不注册系统服务或开机任务。

查看新版说明后，将以下 `vX.Y.Z` 替换为你选择的版本：

```bash
# 仅下载并校验，不切换安装
python scripts/cli.py download-update --version vX.Y.Z

# 确认下载并安装，保留旧版本备份
python scripts/cli.py install-update --version vX.Y.Z --confirm
```

原地安装适用于 v1.6.0 起带文件清单的官方便携 ZIP。更新先校验 SHA-256、在临时目录安装依赖并检查 CLI，再切换目录；保留旧安装备份、账号配置和浏览器 Profile。本地文件有修改、目录含链接或存在文件冲突时会停止。Git／Skill 管理器安装可使用检查和下载功能，实际升级请通过原安装方式完成。旧版本需手动升级到 v1.6.0 一次才能获得本功能。详细行为和恢复方法见[更新指南](./docs/UPDATES.md)。

### 使用抖音功能

1. **检查环境**

   > 使用 `douyin-env` 检查并配置这个 Skill。

2. **完成登录**

   > 用默认账号检查抖音登录状态；如果没登录，把二维码展示给我。

3. **直接描述任务**

   > 搜索“城市夜景”，列出 5 条作品的标题、作者、类型和链接。

   > 用工作账号把这 3 张图片和文案填进图文发布页，选择合适音乐，只预览，不要发布。

4. **单独确认发布**

   > 我已经检查页面，确认发布。如果发布结果没有明确确认，不要重试。

首次登录会保存独立的本地 Chrome Profile。后续 CLI 会优先复用已有的本地 Chrome 调试实例，不会因为默认 headless 偏好重启已经登录的 headed Chrome；没有可用实例时才启动 Chrome。偶尔出现验证码、身份验证或风控页时，CLI 会在必要时切换为可见浏览器，等你手动处理后再继续。

## 它对 Agent 生态的意义

这个仓库更大的价值，不是宣称已经统一了所有社交平台，而是把“Agent 决定做什么”和“真实浏览器被允许做什么”分开。

| 层次 | 当前仓库给出的实现 | 可以复用的方向 |
| --- | --- | --- |
| Skill 契约 | 在 `SKILL.md` 中记录意图、步骤、安全边界与失败处理 | 可被理解开放 Agent Skills 格式的客户端读取 |
| 执行契约 | 明确参数和结构化 JSON 结果 | 其他 Agent 或工具协议可以复用同一个 CLI 边界 |
| 本地会话 | 独立 Chrome Profile 与仅限 loopback 的 CDP | 适合需要用户保持登录、又不希望上传会话的场景 |
| 人工检查点 | 可见浏览器验证与显式发布确认 | 可用于其他高风险或不可逆网页动作 |
| 结果语义 | 区分已确认、未执行和点击后无法确认 | 减少 Agent 过度自信地汇报完成 |
| 平台适配层 | 抖音 URL、选择器和创作者流程位于共享运行时之后 | 未来平台可以替换适配层，而不必放弃全部安全约束 |

根目录 [`SKILL.md`](./SKILL.md) 采用开放的 [Agent Skills 规范](https://agentskills.io/specification)。OpenClaw 同样遵循该规范，并且是当前仓库已经写明完整安装流程的客户端。其他客户端的执行兼容尚未进入 CI，因此这里强调的是可复用结构，不是“开箱即用支持所有 Agent”。

## 从抖音开始，但不只考虑抖音

当前实现仍然是抖音专用的：URL、页面选择器、登录页、创作者表单和内容类型都不能直接搬到另一家平台。更通用的是它们外围的结构：

```mermaid
flowchart LR
    A["用户意图"] --> B["Agent Skill"]
    B --> C["结构化 JSON CLI"]
    C --> D["本地浏览器运行时"]
    D --> E["人工检查点"]
    D --> F["平台适配层"]
    F --> G["抖音 · 当前已实现"]
    F -. "未来适配工作" .-> H["其他社交 / 创作者平台"]
```

未来如果为其他社交或创作者平台增加适配器，可以复用 Skill 到 CLI 的边界、浏览器生命周期、本地 Profile、超时、结果状态与人工复核策略；但仍必须重新实现并验证登录、URL、选择器、业务规则和平台合规边界。

当前仓库没有交付其他平台适配器。更完整的边界说明见 [Agent 生态设计说明](./docs/AGENT_ECOSYSTEM.md)，维护者实现适配器时请参考 [适配器编写指南](./docs/ADAPTER_AUTHORING.md)，阶段计划见 [ROADMAP.md](./ROADMAP.md)。

## 5 个可组合 Skills

| Skill | 负责什么 | 典型意图 |
| --- | --- | --- |
| [`douyin-auth`](./skills/douyin-auth/SKILL.md) | 登录状态、二维码、短信验证、多账号 | “切到工作号并检查登录” |
| [`douyin-explore`](./skills/douyin-explore/SKILL.md) | 搜索公开作品、读取 video/note 详情、查看热门话题 | “查找 7 条露营内容” |
| [`douyin-publish`](./skills/douyin-publish/SKILL.md) | 填写图文/视频、封面或音乐、校验、确认发布 | “填好内容，先让我复核” |
| [`douyin-interact`](./skills/douyin-interact/SKILL.md) | 单次点赞、收藏、评论、获取分享链接 | “评论这条并返回结果” |
| [`douyin-env`](./skills/douyin-env/SKILL.md) | 安装、自检、迁移、环境排障 | “检查 Chrome 和依赖” |

主入口 [`SKILL.md`](./SKILL.md) 负责多步骤路由。子 Skill 内的脚本路径使用 OpenClaw 推荐的 [`{baseDir}` 规则](https://docs.openclaw.ai/tools/creating-skills)，因此不依赖 Agent 当前所在目录。

## 安全设计与能力边界

### 会做

- 通过抖音网页版 / 创作者中心网页版操作公开页面。
- 在 loopback Chrome 中保留登录状态并支持多个命名 Profile。
- 在需要验证码或身份验证时展示浏览器，等待用户处理。
- 发布前检查标题、正文、图片或视频、音乐或封面和按钮状态。
- 对不确定的页面结果返回明确状态，提醒用户人工确认。

### 不会做

- 绕过验证码、身份验证、风控或平台频率限制。
- 回复评论、私信、草稿管理或定时发布。
- 批量养号、刷量、批量互动、用户主页全量抓取或完整运营流水线。
- 在发布结果未知时自动重试，或在点赞/收藏状态未知时再次点击。

> [!WARNING]
> 网页结构会变化，自动化也可能被平台限制。请保持合理频率，并在重要操作后查看真实页面。使用者需要自行遵守适用法律、平台规则和内容授权要求。

## 当前实现架构

```mermaid
flowchart LR
    A["用户意图"] --> B["Agent"]
    B --> C["5 个 Skills"]
    C --> D["Python JSON CLI"]
    D --> E["Node.js CDP bridge"]
    E --> F["Chrome · 127.0.0.1"]
    F --> G["抖音网页"]
    D -. "配置与 Profile" .-> H["~/.douyin-skills/"]
```

- `scripts/cli.py` 是唯一公开命令入口，成功与失败都输出 JSON。
- Python 只使用标准库；Node.js 端仅依赖 `ws`，版本由 `package-lock.json` 锁定。
- Chrome launcher 负责跨平台查找浏览器、端口检查、Profile 隔离、已有调试实例复用和必要的 headless/headed 切换。
- CDP bridge 通过超时受控的 HTTP/WebSocket 调用驱动页面，不向局域网或公网暴露调试端口。
- 页面模块按认证、搜索、发布和互动拆分，公共 URL、等待与错误处理单独复用。
- 平台相关行为已通过显式适配器隔离；[Agent 生态设计说明](./docs/AGENT_ECOSYSTEM.md)说明可复用边界，[适配器编写指南](./docs/ADAPTER_AUTHORING.md)说明在声称支持其他平台前需要具备的证据。

## 环境要求

| 组件 | 最低版本 / 要求 |
| --- | --- |
| Python | 3.9+，仅标准库 |
| Node.js | 18+ |
| npm | 用于 `npm install` / `npm ci` |
| Chrome / Chromium | 支持 remote debugging |
| 图形环境 | 仅在人工验证码、身份验证或风控阶段必需 |

CLI 会检查 PATH 和 Windows、macOS、Linux、WSL 的常见浏览器位置。也可以显式指定：

```bash
CHROME_BIN=/absolute/path/to/chrome python scripts/cli.py doctor
```

Linux 容器以 root 运行时会按 Chrome 要求加入 `--no-sandbox`；普通用户环境不会主动关闭浏览器沙箱。

## CLI 参考

所有命令均返回 JSON。使用命名账号时，把全局参数放在子命令之前：

```bash
python scripts/cli.py --account work check-login
```

无需启动 Chrome 即可读取已安装的运行时版本和结果契约版本：

```bash
python scripts/cli.py version
```

Agent 集成应遵守 [JSON 结果契约](./docs/RESULT_CONTRACT.md)中定义的最小字段与结果确定性规则。

| 分类 | 命令 | 说明 |
| --- | --- | --- |
| 运行时 | `version` / `capabilities` | 不启动 Chrome，返回版本或命令参数、影响类型和确认要求 |
| 环境 | `browser-status` | 只连接现有调试端口，不启动 Chrome，不改变页面 |
| 环境 | `doctor` | 检查 Python、Node.js、`ws`、Chrome 和图形环境 |
| 认证 | `check-login` | 检查登录、风控与人工验证状态 |
| 认证 | `get-qrcode` / `wait-login` | 获取二维码并单次等待扫码结果 |
| 认证 | `send-code` / `verify-code` | 发送与校验短信验证码 |
| 账号 | `list-accounts` | 列出命名账号与默认账号 |
| 账号 | `add-account` / `remove-account` | 登记或移除命名账号 |
| 账号 | `set-default-account` | 设置默认命名账号 |
| 账号 | `update-account` | 修改账号描述，保留端口和 Profile |
| 发现 | `search-videos` | 按关键词搜索，默认 7 条、最多 20 条 |
| 发现 | `get-trending-topics` | 读取公开热门话题，最多 20 条 |
| 发现 | `get-video-detail` | 读取数字 ID 或公开 video/note 链接 |
| 发布 | `fill-publish-image` | 校验绝对图片路径并填写图文表单 |
| 发布 | `select-music` | 按候选名称选择可用音乐 |
| 发布 | `validate-publish` | 读取发布页字段和按钮状态，不点击发布 |
| 发布 | `click-publish --confirm` | 显式确认后执行一次发布点击 |
| 发布 | `fill-publish-video` / `set-video-cover` | 上传本地视频、填写文案及设置封面 |
| 发布 | `validate-publish-video` | 核对视频上传、文案、封面及按钮状态 |
| 发布 | `click-publish-video --confirm` | 显式确认后执行一次视频发布点击 |
| 互动 | `like-video` / `favorite-video` | 确保明确作品已点赞/收藏，并尽量确认状态 |
| 互动 | `comment-video` | 仅在输入框和发送控件明确可见时尝试一次评论 |
| 互动 | `get-interaction-state` | 只读查看当前点赞/收藏状态，不点击 |
| 互动 | `share-video` | 返回作品公开链接，并尽力写入剪贴板 |

运行 `python scripts/cli.py --help` 或对应子命令的 `--help` 查看完整参数。

页面会话丢失时，登录和发现命令创建独立标签页；发布后续步骤会要求先准备表单或显式指定页面，不会复用任意标签页。升级后需要继续已有表单时，先运行 `browser-status --include-tabs`，再在子命令前添加 `--target-id <页面ID>`。详见[运行时诊断与迁移说明](./docs/RUNTIME.md)。

### 发布状态不能混为一谈

| 返回状态 | 含义 | 下一步 |
| --- | --- | --- |
| `publish_confirmed` | 页面出现明确成功信号 | 可以报告已确认发布 |
| `publish_clicked_unconfirmed` | 已点击，但页面没有给出可靠结果 | 去作品管理核对，**不要重试** |
| `publish_outcome_unknown` | 指令期间异常，无法确认是否已点击 | 去作品管理核对，**不要重试** |
| `success: false` | 校验或执行失败；仍需检查 `status`、`clicked`、`retry_safe` | 只有确认未点击时，才按校验错误修复 |

点赞与收藏现在会在页面提供状态证据时读取点击前后状态。`state: already_active` 表示没有再次点击；`state_verified: false` 仍表示最终状态不可靠，Agent 应如实说明并停止重复操作。需要只读核对时使用 `get-interaction-state`。

## 本地数据

默认数据目录为 `~/.douyin-skills/`，可以通过 `DOUYIN_SKILLS_HOME` 改到其他本地位置。这里可能包含命名账号配置、运行状态和 Chrome Profile：

- 不要提交到 Git 仓库。
- 不要上传到网盘、Issue 或第三方服务。
- `remove-account` 只移除账号登记，不承诺删除 Profile 数据。
- 配置损坏时先备份并报告，不自动重建或覆盖。

## 项目结构

```text
.
├── SKILL.md                  # 多步骤入口与共同约束
├── skills/                   # 5 个可组合子 Skill
├── scripts/
│   ├── cli.py                # 统一 JSON CLI
│   ├── browser_runtime.py    # 与平台无关的 Python CDP 客户端
│   ├── cli_contract.py       # JSON 参数错误与命令发现
│   ├── doctor.py             # 环境诊断
│   ├── chrome_launcher.py    # Chrome 生命周期与 Profile
│   ├── cdp_client.mjs        # Node.js CDP bridge
│   └── douyin/               # 认证、发现、发布、互动模块
├── tests/                    # Python 单元测试与 Node.js bridge 测试
├── fixtures/page_states/     # 合成状态契约回归 fixtures
├── assets/                   # README 与社交预览视觉资产
├── docs/                     # Agent 生态、适配器设计与编写指南
├── ROADMAP.md                # 以验证证据为门槛的路线图
└── .github/                  # CI、依赖更新与协作模板
```

## 开发与验证

`python scripts/smoke_browser.py` 使用临时独立 Profile，在真实 Chrome 中测试本地合成页面。`python scripts/validate_release.py` 要求已提交所有受跟踪改动，会构建两次、比较字节与校验和，再运行解压后的离线 CLI。两项检查都纳入 CI，不使用真实抖音账号。

```bash
npm ci
python -m compileall -q scripts tests/python
python -m unittest discover -s tests/python -v
python scripts/validate_fixtures.py
python scripts/validate_repository.py
npm run check
npm test

python -m pip install ruff==0.16.2
ruff check scripts tests/python
ruff format --check scripts tests/python
```

排查页面漂移报告时，可以只重跑相关的合成状态，例如 `python scripts/validate_fixtures.py --flow detail`，或精确指定 `python scripts/validate_fixtures.py --fixture-id detail-page-drift`。

CI 在 Windows（Python 3.13 / Node.js 24）与 Ubuntu（Python 3.9 / Node.js 18）运行测试，并单独检查 Ruff；同时验证[合成页面状态 fixtures](./fixtures/page_states/README.md)的预期结果语义与隐私规则。真实账号登录、验证码和发布不会在 CI 中执行；这类端到端结果仍取决于当时的账号、页面和平台策略。完整的发布门槛与非承诺范围见[验证与支持边界](./docs/VALIDATION.md)，各版本变化见[更新日志](./CHANGELOG.md)，维护者步骤见[发布流程](./docs/RELEASING.md)。

参与开发前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。开放式工作流和适配器想法可以放到 [GitHub Discussions](https://github.com/zJay26/douyin-skills/discussions)，可复现缺陷与范围明确的工作使用 Issues。安全问题请按 [SECURITY.md](./SECURITY.md) 私下报告，不要在公开 Issue 中粘贴账号或会话数据。

## 常见问题

<details>
<summary><strong>账号信息会被上传吗？</strong></summary>

项目没有远程控制服务；它通过 `127.0.0.1` 连接本机 Chrome，账号配置与 Profile 默认保存在本机。浏览器访问抖音时仍会按网站本身的方式与平台通信。
</details>

<details>
<summary><strong>为什么浏览器突然变成可见窗口？</strong></summary>

CLI 会优先复用已有的本地 Chrome；检测到验证码、身份验证或风控页时，仅在需要人工处理且由本项目跟踪的实例可安全切换时切到 headed 模式。它不会尝试自动绕过。
</details>

<details>
<summary><strong>点击发布后没有明确成功提示怎么办？</strong></summary>

如果状态是 `publish_clicked_unconfirmed`，先去作品管理核对。不要再次点击，否则可能重复发布。
</details>

<details>
<summary><strong>支持视频、回复或批量运营吗？</strong></summary>

支持在页面明确提供输入框和发送控件时尝试一次公开评论，以及经人工复核的图文和视频发布；不支持回复、私信或批量操作。
</details>

## 贡献、许可与声明

欢迎提交聚焦、可测试且符合安全边界的 Issue 与 Pull Request。可从页面兼容性复现、选择器 fixture、更清楚的结果语义、其他 Agent Skills 客户端安装文档，以及平台适配层设计开始。请先阅读 [参与贡献](./CONTRIBUTING.md)和[路线图](./ROADMAP.md)。

本项目采用 [MIT License](./LICENSE)。`douyin-skills` 与抖音、字节跳动及 OpenClaw 均无隶属、授权或官方合作关系；产品名称仅用于说明兼容对象。

<p align="center">
  如果你实际使用过它，欢迎告诉我们哪一步有帮助、哪一步失败了。真实使用反馈比宽泛的兼容性口号更有价值。
</p>
