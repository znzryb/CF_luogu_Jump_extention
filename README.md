# CF_luogu_Jump_extention

Codeforces Div1/Div2 分开举办比赛的洛谷跳转修复

https://greasyfork.org/zh-CN/scripts/549250-codechef-qoj-codeforces-vjudge-luogu-redirect

CodeChef/QOJ/Codeforces → VJudge/Luogu 跳转脚本

## 功能

在 CodeChef、QOJ、Codeforces 题目页面提供跳转到对应 VJudge/Luogu 题目的按钮。

### 特色功能

- **自动处理 Div1/Div2 分开举办的比赛**：当浏览 Codeforces Div2 比赛题目时，自动检测是否存在对应的 Div1 比赛，并通过题目名称匹配找到 Div1 对应题目，生成正确的洛谷链接。
- 支持 CodeChef、QOJ、Codeforces（包括 Gym）
- 可切换为自动跳转模式

## 安装

1. 安装 Tampermonkey 或 Violentmonkey 浏览器扩展
2. 打开 `cf-luogu-jump.user.js` 文件
3. 浏览器会自动提示安装脚本

## 使用

安装后，访问支持的 OJ 题目页面，页面右侧会显示跳转按钮：
- **Jump to Luogu**：跳转到洛谷对应题目
- **Jump to VJudge**：跳转到 VJudge 对应题目

## Div1/Div2 处理逻辑

当访问 Codeforces 的 Div2 比赛题目时（非 Div1+Div2 联合比赛），脚本会：
1. 检测是否为单独举办的 Div2 比赛
2. 查找对应的 Div1 比赛（contest ID - 1）
3. 验证两个比赛是否相关（通过比赛名称）
4. 获取 Div1 的题目列表
5. 通过题目名称匹配找到对应的 Div1 题目
6. 使用 Div1 的链接生成洛谷 URL（因为洛谷只收录 Div1 版本）

如果任何步骤失败，会降级使用原始的 Div2 链接。

## 许可证

GPL-3.0


