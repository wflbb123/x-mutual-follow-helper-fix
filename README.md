# 互关检测助手 for X 1.9.3 账号识别失败修复补丁

修复「互关检测助手 for X」1.9.3 点「开始扫描」没反应、面板一直提示「没识别到你的账号，等页面加载完再试」的问题。

> 非官方仓库，与原插件作者无关。本仓库只含补丁和说明，不含原插件源码。
> 原插件版权归原作者所有，补丁仅供学习和自用。

## 问题

- 插件面板显示「还没扫描过」，点「开始扫描」后没有任何反应，提示停在「没识别到你的账号，等页面加载完再试」。
- 在 x.com 首页、个人主页上都一样，刷新也没用。

## 原因

`content.js` 里的 `getMyHandle()` 只认一个选择器来找当前登录账号的用户名：

```js
document.querySelector('a[data-testid="AppTabBar_Profile_Link"]')
```

X 改版后这个标记没了，函数返回 `null`，`startScan()` 就直接卡死在这一行：

```js
if (!handle) return setProg('没识别到你的账号，等页面加载完再试');
```

而扫描本身根本不需要用户名——`inject.js` 的快速模式只用登录 cookie 里的数字 ID（`viewerId`）去调 X 的 Following 接口。用户名只是个多余的门禁。

## 补丁改了什么

只改两个地方（`content.js` + `manifest.json` 版本号升到 1.9.4）：

1. **`getMyHandle()` 增加 5 个识别来源，按顺序试**，哪个先认出来用哪个：
   1. 原来的 `a[data-testid="AppTabBar_Profile_Link"]`
   2. `a[aria-label="Profile"]`
   3. 左下角账号切换按钮里的 `@用户名`
   4. 左侧主导航里指向个人主页的链接（排除 home / explore / notifications 等已知导航项）
   5. 个人主页上的 `/<用户名>/following` 链接
2. **`startScan()` 不再一认不出就卡死**：先等 5 秒（侧边栏可能是后渲染的），实在认不出用户名也继续扫（快速模式不需要用户名）；只有快速模式失败、又没有用户名可跳关注页时才提示。

其他功能、界面、扫描逻辑都没动。

## 怎么用

### 1. 拿到原版 1.9.3 源码

从 Chrome 应用店下载 1.9.3 的 CRX（扩展 ID：`daijmhpcfmlgjmohmdjacdbcdedacmfo`），解压成文件夹；
或者用 [extensiondownloader.com](https://extensiondownloader.com/extension/daijmhpcfmlgjmohmdjacdbcdedacmfo) 下 ZIP 解压。

### 2. 打补丁

在源码文件夹根目录执行（二选一）：

```bash
git apply fix-1.9.3-to-1.9.4.patch
# 或
patch -p1 < fix-1.9.3-to-1.9.4.patch
```

打完检查一下：`manifest.json` 里的 `version` 应为 `1.9.4`。

### 3. 以「未打包扩展程序」加载

1. 打开 `chrome://extensions`，先把商店版 1.9.3 **停用或删除**（不然会出现两个悬浮按钮）。
2. 打开右上角「开发者模式」。
3. 点「加载已解压的扩展程序」，选择打好补丁的文件夹。
4. 刷新 x.com，点「开始扫描」。

## 验证

- 补丁基于商店版 1.9.3（2026-10-27 发布）制作，`node --check` 校验通过。
- 修复者在自己电脑上验证前请注意：补丁只解决「认不出账号」这一步；如果 X 之后又改了 Following 接口，快速模式可能再出问题，届时插件会提示具体原因。
