# 山山国国的猫呀 🐱

一只会待在桌面上的布偶猫桌宠（macOS + Windows），支持多只宠物随时切换。

## 猫猫档案

> 此猫，名哈哈，布偶，五岁，重十斤。  
> 五千购得，主食皇家猫粮，辅以鲜鸡胸肉。  
> 一身长毛堆雪，蓝眸静如寒潭。  
> ---  
> 它不必出剑，静卧，便是它的江湖。

第二只猫「妮妮」（Nini）也已入驻：蓬松白毛、浅灰面纹、蓝眼粉鼻的布偶，性格乖巧安静。

在系统托盘右键 →「🐾 切换宠物」即可在哈哈 / 妮妮之间切换，托盘图标与桌宠形象会同步更新。

由海豹双色布偶猫照片生成的桌面宠物，支持待机呼吸、眨眼、打哈欠、翘尾巴，以及 4 个右键互动：

| 互动 | 说明 |
|---|---|
| 🚶 散步去 | 左右来回走动，自动镜像 |
| 🦘 蹦高高 | 跳跃抛物线动画 |
| 🐾 悄悄走 | 匍匐前进 |
| 💩 埋粑粑 | 扒拉埋屎 |

## 运行

```bash
cd frontend && npm ci && npm run build   # 构建前端到 out/
cargo tauri dev                         # 源码开发预览（Rust 主进程 + 静态前端）
```

## 打包

```bash
cargo tauri build --bundles dmg,app   # macOS: DMG + APP（需在 macOS 上）
cargo tauri build --bundles nsis      # Windows: NSIS Setup EXE（需在 Windows 上）
```

GitHub Actions 已配置自动构建：推送到 `main` 分支自动出双平台安装包（Artifacts）；打 `v*` tag 自动发布到 Releases。

## 技术栈

- Tauri v2 + Rust（主进程/命令/托盘/本地服务）+ Vite + TypeScript（多页前端）
- 角色素材由 Seedream 生成，Apple Vision 语义抠图处理

## 🤖 接入 Agent 任务状态（Claude Code）

桌宠内置一个本地 Agent Bridge（只监听 `127.0.0.1`，默认端口 `46231`），外部 agent 在「任务完成 / 需要输入」时推送一条事件，桌宠就会：
- **任务完成**：播放开心提醒动作 + 泡泡「🤖 Agent 完成 · …」（绿色描边，30 秒后自动消失，点击可提前关闭）
- **需要输入**：播放注意强调动作 + 泡泡「🤖 Agent 需要你 · …」（橙色描边，同样可停留/点击关闭）

### 0. 一键安装（推荐）

仓库已带安装脚本，自动把 `tools/agent-notify.py` 注册进 `~/.claude/settings.json`（幂等：已存在相同配置时直接跳过；与 `ee-agent-workflow` 等已有 hooks 共存）：

```bash
python3 tools/install-claude-hook.py            # 安装
python3 tools/install-claude-hook.py --check    # 检查是否已装
python3 tools/install-claude-hook.py --dry-run  # 只预览变更
python3 tools/install-claude-hook.py --uninstall  # 卸载
```

脚本只读写 `hooks` 区块、写入前自动备份 `settings.json`、不会打印 env/令牌等敏感字段；仓库移动后重跑一次会自动把旧路径替换为当前绝对路径。

### 1. 手工配置 Claude Code hooks

把下方片段合并进 `~/.claude/settings.json`（全局，所有项目生效；或放进项目 `.claude/settings.json`），把两处 `python3 .../agent-notify.py` 换成仓库里 `tools/agent-notify.py` 的绝对路径（新版嵌套格式；旧版 `{type,command}` 平铺格式同样兼容）：

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 /绝对路径/pet-app/tools/agent-notify.py --kind need-input"
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 /绝对路径/pet-app/tools/agent-notify.py --kind task-complete --text \"Claude 会话已结束\""
          }
        ]
      }
    ]
  }
}
```

- `Notification`：Claude 等待你的输入或权限时触发（对应「✋ 需要输入」泡泡）；
- `SessionEnd`（可选）：一次会话结束时触发（对应「✅ 任务完成」泡泡）。

改完保存即可，无需重启桌宠；hook 里未显式设置 `PET_AGENT_PORT` 时默认走 `46231`。

### 2. 验证

先让桌宠跑起来（`npm run dev`），再随便开一个 Claude Code 会话让它执行需要你确认的工具调用，桌宠应弹出橙色泡泡并播放强调动作。也可以手动验证端点：

```bash
curl -X POST http://127.0.0.1:46231/agent-task \
  -H 'Content-Type: application/json' \
  -d '{"kind":"need-input","text":"测试：请确认执行","source":"claude-code"}'
```

### 3. 把任务/会议送到桌宠后台（提醒）

Claude Code 里直接对 Claude 说「帮我定个任务，今天下午 3 点有个会议」，它会执行仓库里的 `tools/add-reminder.py`，把内容+时间 POST 到桌宠 `/reminders` 端点，桌宠到点弹提醒并做动作：

```bash
python3 tools/add-reminder.py --text "今天下午 3 点有个会议" --at "今天 15:00"
python3 tools/add-reminder.py --text "明天 9:30 站会" --at "明天 09:30"
python3 tools/add-reminder.py --text "发版" --at "2026-11-05T18:00:00+08:00"
python3 tools/add-reminder.py --text "提前 5 分钟提醒的会议" --at "今天 15:00" --lead 5
```

- `--at` 支持：`今天 HH:MM` / `明天 HH:MM` / `HH:MM`（今天）/ ISO 时间；
- `--lead N`（可选，0~1440）：提前 N 分钟提醒。缺省/0 = 到点提醒；带提前量时提前那次即唯一提醒，到点不再重复；
- 底层等价于 `POST http://127.0.0.1:46231/reminders`，body `{"text":"…","dueAt":"<ISO 时间>","leadMinutes":5}`（`leadMinutes` 可选，同上语义），复用桌宠提醒系统（持久化到 `reminders.json`，重启不丢）。

### 4. 一键安装 Claude 技能（pet-reminder）

按 Claude Code 的 Agent Skills 机制做成的技能：装到 `~/.claude/skills/pet-reminder/` 全局目录，所有项目可用。在 Claude Code 里说「**小猫咪 帮我**加个会议，今天下午 3 点」即可触发，Claude 会按技能指示把内容+时间 POST 到桌宠后台（也可直接 `/pet-reminder` 显式调用）：

```bash
python3 tools/install-claude-skill.py            # 安装/更新（幂等）
python3 tools/install-claude-skill.py --check    # 检查是否最新
python3 tools/install-claude-skill.py --list     # 列出全局技能
python3 tools/install-claude-skill.py --uninstall --dry-run
```

技能包含：SKILL.md（frontmatter 含「小猫咪 帮我」触发短语）+ 自包含的 `scripts/add-reminder.py`，请求对象与接口地址写死在技能正文里。

### 5. 安全与自定义

- Bridge 只监听 `127.0.0.1` 回环地址，不暴露到局域网；body 上限 64KB，payload 经白名单校验（`agent-task`：`kind` 只允许 `task-complete` / `need-input`、`text` 最长 400 字；`reminders`：`text` 最长 500 字、`dueAt` 必须可解析为时间），非法请求一律 4xx。
- 端口可通过环境变量 `PET_AGENT_PORT` 修改（hook 脚本与 `add-reminder.py` 自动读取同一环境变量）；端口被占用时桌宠会启动失败并提示，请换端口并同步改 hook。
- 其他 agent（如自定义脚本、CI 通知）只要向 `/agent-task` POST 同样的 `{kind, text}` 结构即可接入；同一事件 3 秒内自动去重。


## 版本更新

| 版本号 | 时间 | 改动内容 |
|---|---|---|
| 1.8.0 | 2026-12-10 | 界面焕新「温润布偶风」：大圆角收为克制圆角、厚重阴影改细描边 + 低饱和柔光，米白暖棕配色更贴合布偶猫调性；全站彩色 emoji 改为统一线性 SVG 图标（互动/优先级/待办操作/提醒/箱子），优先级改 P1–P5 标签 + 色条；排版层级化（分组标题、等宽数字、字重字号分档、设置项分隔线）；修掉橙色 fallback 与 spec 棕色系串色，切换宠物时界面自动跟随；小屋与提醒页内联样式收拢到 index.css，待办箱补主题注入 |
| 1.7.0 | 2026-11-25 | 修复 macOS 小屋/提醒窗拖动不跟随（改用桌宠同款原生跟随方案）；待办四 tab（进行中/过期/已完成/放弃）显示所有日期条目；列表表格化（优先级/到期/创建时间，点表头排序）；新增「放弃」状态与必填理由；待办箱子透明化 + 素材留白补偿贴边 + 角标防裁切；过期提示改相对时长（X 分钟/小时/天） |
| 1.6.1 | 2026-11-20 | 动画帧改用 256 色调色板 PNG（pngquant，quality 75–95），打包素材 14 MB → 5.4 MB，安装包体积约减半；102 张 512×512 无损母版保留在 `assets-original/` 并保留 git 历史；`core-ip` 母版不再进包；修复 pet-spec 版本号长期停留在 1.4.1；素材校验脚本区分运行时帧与仓库母版 |
| 1.6.0 | 2026-11-19 | 重复提醒（每小时/每天/工作日/每周，到点自动推进）；提醒弹窗「稍后提醒」5/10/30 分钟（重复提醒另建副本不改节奏）；右键菜单快捷提醒（喝水/活动/休息）；桌宠窗口位置记忆（Moved 节流落盘 + 多屏可见性校验）；设置区开机自启开关（LaunchAgent）；「节日」改名「纪念日」；待办一键清除已过期；面板与提醒卡片整块可拖；pet-reminder 技能支持 repeat |
| 1.5.1 | 2026-11-11 | 小屋（dashboard）与添加闹钟（reminder）窗口支持鼠标拖动；闹钟本地 HTTP 接口闭环：新增查询全部/单条、更新、删除，AI 可经接口定位并变更/取消提醒；修复 axum 0.8 路由参数语法导致 agent-bridge 启动 panic；同步 pet-reminder 技能文档与脚本（list/get/update/delete） |
| 1.5.0 | 2026-11-11 | 桌面框架由 Electron 迁移到 Tauri v2（Rust 主进程 + Vite 多页前端），安装包体积与运行内存下降；三窗口、托盘/右键菜单、双宠切换、4 个互动动画、提醒调度、纪念日、agent-bridge、技能安装、历史数据迁移与系统通知等主链路在 Tauri 下复刻；素材处理 Node 脚本保留不迁；GitHub Actions 改造为 Tauri 双平台打包 |
| 1.4.1 | 2026-11-09 | 多帧素材边缘白边优化（哈哈待机/走动/跳跃/通知等帧 + 妮妮走动帧，手动修边版）；拖拽体验优化：悬空图显示放大与待机视觉协调，松手即时回待机不再残留 |
| 1.4.0 | 2026-11-05 | 新增「拖拽悬空」状态：拖起桌宠时切换为被提起的悬空姿态（哈哈/妮妮各 1 帧全身像新素材，脚部自然蜷缩、不显示手），放下后回到待机；修复 bury 动画第 5 帧腿部缺口（哈哈运行时素材替换为补腿修复版） |
| 1.3.1 | 2026-11-03 | 修复打包版面板「安装技能」失败：技能安装器与资源（install-claude-skill.py / add-reminder.py / skills）经 extraResource 随包输出为真实文件，打包环境改用 resourcesPath 定位，不再指向不可访问的 asar 内路径 |
| 1.3.0 | 2026-11-03 | Claude Code 打通：Agent 任务状态实时上桌宠（需要输入/任务完成泡泡，多会话堆叠）；「定任务/会议 → 后台提醒」本地接口（`POST /reminders`，支持 `leadMinutes` 提前提醒）；一键安装 Claude hooks 与 `pet-reminder` 技能（`~/.claude/skills`），小屋面板新增「🤖 Claude 技能」安装入口与案例按钮 |
| 1.2.0 | 2026-10-14 | 节日待机系统：按日期自动切换特殊待机帧（首个节日：妮妮生日 08-19，戴生日帽+蛋糕）；小屋面板改为 tab 布局（主页/节日/更新日志），节日页支持预览任意节日效果；纪念日配置可通过 `src/anniversaries/index.json` 扩展 |
| 1.1.0 | 2026-10-10 | 多宠物支持：新增第二只宠物「妮妮」（Nini）并补齐整套 50 帧素材；托盘菜单新增「🐾 切换宠物」，切换时桌宠形象与托盘图标同步更新；素材与 QA 工具链多宠物化 |
| 1.0.1 | 2026-09-29 | 新增自动更新：托盘菜单与小屋面板支持「检查更新」，GitHub Releases 有新版本时弹窗/系统通知提示并直达下载页 |
| 1.0.0 | 2026-09-29 | 首发版本：布偶猫「哈哈」桌宠上线，支持待机呼吸、眨眼、打哈欠、翘尾巴及 4 个右键互动（散步去/蹦高高/悄悄走/埋粑粑）；完成素材白边治理与托盘图标透明化修复；原图素材移出 git 跟踪，仓库历史瘦身 |

---

Code by Doubao 🐱
