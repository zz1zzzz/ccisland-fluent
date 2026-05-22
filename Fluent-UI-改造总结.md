# CCIsland Fluent Design UI 改造总结

## 概述

将 CCIsland 的 UI 从 **Apple 设计语言** 改造为 **Windows 11 Fluent Design**，保留全部功能，只改变视觉风格。

## 修改的文件

| 文件 | 改动类型 |
|------|---------|
| `apps/cc-island/src/renderer/styles.less` | 828 行全面重写（核心） |
| `apps/cc-island/src-tauri/src/tray.rs` | 5 行 RGB 颜色值更新 |

## 设计 Token 映射

| 元素 | 改造前 (Apple) | 改造后 (Fluent) |
|------|---------------|-----------------|
| **字体** | SF Pro Display / SF Pro Text | Segoe UI Variable |
| **等宽字体** | SF Mono | Cascadia Code |
| **主色** | #0071e3 / #2997ff (Apple Blue) | #60cdff (Windows 11 Accent) |
| **成功色** | #34c759 | #6ccb5f |
| **警告色** | #ff9f0a | #ff8c42 |
| **错误色** | #ff3b30 | #e81123 |
| **Thinking 色** | Apple Blue | #8764b8 (紫色) |
| **药丸圆角** | 980px (苹果药丸) | 20px (小圆角矩形) |
| **面板圆角** | 16px | 12px |
| **按钮圆角** | 980px | 8px (标准控件) |
| **毛玻璃** | saturate(180%) blur(20px) | blur(40px) saturate(125%) brightness(120%) |
| **阴影** | 单层软阴影 | 分层 elevation |
| **动画曲线** | ease-apple (0.25,0.1,0.25,1.0) | ease-decel / ease-standard |
| **切换开关** | iOS 风格 (32×18) | Windows 11 (40×20) |
| **滚动条** | 3px 细条 | 6px 悬浮式 |
| **字距** | -0.12px (负字距) | 正常间距 |
| **背景不透明度** | 65%～85% | 95% (5% 透明度) |

## 背景色不透明度

| 变量 | 值 | 用途 |
|------|-----|------|
| `@fluent-bg-mica` | rgba(32, 32, 32, **0.95**)| 紧凑药丸背景 |
| `@fluent-bg-layer` | rgba(44, 44, 44, **0.95**)| 悬停层 |
| `@fluent-bg-card` | rgba(45, 45, 45, **0.95**)| 卡片背景 |
| expanded panel | rgba(32, 32, 32, **0.95**)| 展开面板基底 |

## 保留的功能（未修改）

- ✅ 三态窗口模型 (Hidden / Compact / Expanded)
- ✅ 系统托盘 + 动态图标 + 右键菜单
- ✅ 审批卡片 (Deny / Allow / Always)
- ✅ 问答卡片 (Option Chips + 文本输入)
- ✅ 多会话切换
- ✅ 聊天历史 + 活动日志
- ✅ 自动批准开关 + 终端跳转
- ✅ 通知机制
- ✅ HTML 结构、TypeScript 逻辑、Tauri 配置均未改动

## 构建方法

```bash
cd apps/cc-island
pnpm less                          # 编译 CSS
pnpm build:renderer                # 编译前端
pnpm tauri:dev                     # 开发模式运行
# 或
cd apps/cc-island/src-tauri
cargo build --release              # 构建发布版 exe
```

## 输出位置

- 开发版 exe: `apps/cc-island/src-tauri/target/debug/cc-island.exe`
- 发布版 exe: `apps/cc-island/src-tauri/target/release/cc-island.exe`
- 桌面快捷: `D:\桌面\cc-island.exe`
