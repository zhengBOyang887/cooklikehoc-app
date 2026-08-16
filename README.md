# 🐔 像老乡鸡那样做饭 · Cook Like HOC

一个**完全本地离线**的做菜应用：做菜指南 + 抽卡食堂 + 菜品库，一键打包成 Android App。

> 🎴 抽到什么，今天就做什么！

## ✨ 功能

| 模块 | 说明 |
|------|------|
| 📖 **做菜指南** | 新手下厨三步走、调味速查、15 个分类攻略、今日推荐、新手第一道菜 |
| 🎴 **抽卡食堂** | SSR/SR/R/N 四档稀有度卡池（4%/12%/34%/50%）、十连保底 SR+、80 抽大保底 SSR、每日签到 +300 鸡票、每日免费抽、重复卡折返、图鉴收集 |
| 🥘 **菜品库** | 323 道菜谱：搜索 / 分类 / 稀有度 / 难度 / 收藏筛选，详情含原料、分步做法、预计耗时；无实拍图的菜自动生成矢量插图 |

**所有进度（鸡票、图鉴、保底、收藏）保存在浏览器本地，完全离线可用。**

## 📱 手机安装

1. 下载 [`apk/像老乡鸡那样做饭_手机版_v1.0.apk`](apk/像老乡鸡那样做饭_手机版_v1.0.apk)（5.8 MB）
2. 传到手机 → 点击安装 → 允许「未知来源」→ 完成
3. 支持 Android 7.0+，安装后无需联网

## 💻 网页版

双击 [`web/index.html`](web/index.html) 即可在电脑浏览器使用；也可以部署到 GitHub Pages 后在手机浏览器访问。

## 📁 目录结构

```
├── web/        # 网页版应用（index.html + data.js + images/）
├── android/    # Android 工程（WebView 壳，Gradle 构建）
├── apk/        # 打包好的安装包
└── docs/       # 安装说明
```

## 🛠️ 重新打包（Android）

```powershell
cd android
gradle assembleDebug
# 输出：app/build/outputs/apk/debug/app-debug.apk
```

## ⚠️ 数据来源与免责声明

- 菜谱文字整理自 **《老乡鸡菜品溯源报告》**，数据整理自 GitHub 项目 [Gar-b-age/CookLikeHOC](https://github.com/Gar-b-age/CookLikeHOC)，并做归纳、编辑与整理
- 菜谱为**门店/中央厨房配方**（克重按大批量计算），在家制作请按比例缩小（详见 `web/index.html` 内「读谱须知」）
- 本仓库**非老乡鸡官方项目**，与老乡鸡及 CookLikeHOC 无任何关联；应用仅作学习 / 娱乐用途
- 本项目代码（网页应用与 Android 壳）采用 [MIT](LICENSE) 协议；菜谱数据版权归原始来源所有，请勿用于商业用途

## 🧰 技术栈

- 网页版：原生 HTML / CSS / JavaScript（零依赖，单文件 + 数据文件）
- Android：Java + WebView（`android/app/src/main/java/com/clh/cookapp/MainActivity.java`），无第三方依赖
