# <img src="https://wincyfu.cn/products/wincystick/assets/44043.png" width="32" align="absmiddle" alt="" /> WincyStick

**把想做的事，留在眼前。**

[![版本](https://img.shields.io/badge/Beta-0.2.0-2f4f4f?style=flat-square)](https://github.com/wincyfu/WincyStick-Beta/releases/tag/beta0.2.0) [![系统要求](https://img.shields.io/badge/macOS-14%2B%20%7C%20Apple%20Silicon-4a5d4e?style=flat-square)](INSTALL.md) [![产品官网](https://img.shields.io/badge/官网-wincyfu.cn-5b533b?style=flat-square)](https://wincyfu.cn/zh/products/wincystick)

WincyStick 是一款为 Mac 设计的轻量桌面便签计划与回顾工具。随手记下今天要做的事，把日、周、月计划留在桌面一角，通过自动整理的周、月、年回顾与年度热力图看见自己的行动与积累。

<p align="center">
  <a href="https://wincyfu.cn/zh/products/wincystick">
    <img src="https://wincyfu.cn/products/wincystick/assets/wincystick-final-frame.jpg" width="100%" alt="WincyStick 桌面便签与产品官网预览（点击访问官网）" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/wincyfu/WincyStick-Beta/releases/download/beta0.2.0/WincyStick-Beta.zip"><strong>下载 Beta 0.2.0（Apple 芯片 Mac）</strong></a>
  ·
  <a href="https://wincyfu.cn/zh/products/wincystick"><strong>访问产品官网</strong></a>
  ·
  <a href="INSTALL.md">安装指南</a>
  ·
  <a href="https://github.com/wincyfu/WincyStick-Beta/issues/new/choose">反馈与建议</a>
</p>

## 下载与安装

- **下载最新版**：[WincyStick-Beta.zip](https://github.com/wincyfu/WincyStick-Beta/releases/download/beta0.2.0/WincyStick-Beta.zip)（[查看发布页与 SHA256 校验](https://github.com/wincyfu/WincyStick-Beta/releases/tag/beta0.2.0)）
- **产品官网**：[wincyfu.cn/zh/products/wincystick](https://wincyfu.cn/zh/products/wincystick)（[English](https://wincyfu.cn/en/products/wincystick)）
- **系统要求**：搭载 Apple 芯片（M 系列）的 Mac，macOS 14 或更高版本（暂不支持 Intel Mac）。

1. 下载并解压 `WincyStick-Beta.zip`，将 `WincyStick Beta.app` 拖入「应用程序」目录。
2. 首次启动时，如遇到 macOS 安全拦截，请前往「系统设置 → 隐私与安全性」，点击「仍要打开」。
3. 更多安装、更新与卸载说明请参阅 [安装指南](INSTALL.md)。

> 当前免费 Beta 0.2.0（构建 4）使用临时签名，尚未经过 Apple 公证，因此首次打开可能出现系统安全提示。无需关闭 Gatekeeper 或 SIP。

## 核心功能

### 随手记，不打断

把每日待办、本周想推进的方向和本月计划留在同一张便签里。需要临时记录时，按快捷键呼出快捷便签，每行一条批量存入今日待办，也可以为任意事项添加多条补充备注。

<p align="center">
  <img src="https://wincyfu.cn/products/wincystick/assets/home-notes.png" width="72%" alt="WincyStick 主便签与快捷便签界面" />
</p>

- **日 / 周 / 月同屏规划**：上方写本月与本周方向，下方按日展开待办，支持单日与跨天任务。
- **快捷便签批量录入**：随时呼出快捷便签，写完按 `⌘ + Return` 批量追加到今天。
- **灵活整理**：勾选原位划线，支持改期、暂放、重要标记、拖动排序与多步撤销。
- **留在桌面一角**：八种纸色（暖黄、浅绿、浅蓝、淡粉、浅紫、米黄、米白、雾灰蓝），自由移动与缩放，靠近屏幕左上角自动吸附贴齐。

### 周、月、年回顾与年度热力图

记录不只是打勾。WincyStick 会根据本地计划与完成记录自动整理周、月、年回顾，配合年度完成热力图，让你随时回头看见自己的推进轨迹。

<p align="center">
  <img src="https://wincyfu.cn/products/wincystick/assets/review-week.webp" width="100%" alt="WincyStick 每周回顾界面" />
</p>

<p align="center">
  <img src="https://wincyfu.cn/products/wincystick/assets/review-year.webp" width="100%" alt="WincyStick 年度回顾与全年完成热力图" />
</p>

- **本机自动整理**：基础回顾由本地规则整理，不依赖云端服务，并支持手动补充个人总结。
- **搜索与找回**：支持全文搜索定位原记录，提供「最近删除」恢复功能。
- **同步到 Obsidian**：可将周、月、年回顾单向同步至你指定的 Obsidian 库，自动区域外保留个人笔记，遇到冲突或外部改动时自动停止覆盖并提示。
- **本地安全存储**：数据保存在本机，无需注册账号；每日首次修改前自动备份（保留最近 30 天），支持 Markdown 导出与备份恢复。

## 常用快捷键

| 操作 | 快捷键 |
| --- | --- |
| 唤回主便签 | `Control + Option + Command + P` |
| 呼出快捷便签 | `Control + Option + J` |
| 快捷便签批量保存到今天 | `Command + Return` |
| 主便签保存事项 | `Return` |
| 添加补充备注 | `Shift + Return` |
| 隐藏窗口 | `Command + W`（点击 Dock 图标或快捷键可重新唤回） |

## 了解更多与产品官网

访问 [WincyStick 产品官网](https://wincyfu.cn/zh/products/wincystick)，查看完整交互演示、八种纸色预览与常见问题解答。

- [安装指南](INSTALL.md) · [已知限制](KNOWN_ISSUES.md) · [隐私说明](PRIVACY.md) · [试用条款](TERMS.md)

## 反馈

欢迎通过 [Issues](https://github.com/wincyfu/WincyStick-Beta/issues/new/choose) 或 [官网反馈入口](https://wincyfu.cn/zh/contact/letter?feedback=wincystick) 提交问题与建议。上传截图前请遮挡私人记录。

如果 WincyStick 对你有帮助，欢迎点一个 Star 关注后续更新。
