# 糖跡 GlucoTrail — 界面原型（可上傳版）

這個倉庫只有一個用途：把**界面原型**以靜態網頁形式公開，讓人用手機瀏覽器就能看。

> **⚠️ 這是界面原型，不是 App。**
>
> - 不能安裝、不能提審、**不會保存任何數據**（純前端、離線可開、無後端）
> - 頁面中的**血糖讀數等全部是虛構示例數據**
> - 界面文案取自已審定的字符串資源，但**尚未經律師終審**
> - 正式版 App 的設計方案、法律文件（律師包／私隱政策／服務條款／MDRO 查詢函）**不在本倉庫**，
>   它們放在私有倉庫 `zhb6795-a11y/glucose-monitor`，不對外公開。

## 線上預覽

<https://zhb6795-a11y.github.io/glucotrail-prototype/>

在手機用 Safari 打開該網址即可；也可以「分享 → 加入主畫面」放一個圖標
（那是網頁書籤，不是 App）。

## 倉庫結構

| 分支 | 內容 | 用途 |
|---|---|---|
| `main` | 只有本檔 | 倉庫說明頁 |
| `gh-pages` | `index.html` ＋ `README.txt` | **GitHub Pages 的發布來源** |

`gh-pages` 分支的兩個檔案與壓縮包 `界面原型-可上传-20261224.zip`
（2026-12-24 生成）**位元相同**：

```bash
shasum -a 256 index.html
# ee19650a1569601148d05ec84d464194d99199526e7c766fd575a36c5a5aadb9  index.html
```

## 本地預覽

`index.html` 是單檔、完全自包含、無外部依賴 → 直接用瀏覽器開啟即可，不需要任何伺服器。

## 換成別的托管方式

把 `index.html` 放到站點根目錄就行：

- Netlify Drop：把解壓後的資料夾拖進頁面
- 任何靜態伺服器：把 `index.html` 放進 Web 根目錄

---

*This repository contains a UI prototype only — not the App. It cannot be
installed, cannot be submitted for App Store review, and stores no data. All
readings shown (blood glucose etc.) are fictional sample data. The design
documents, legal packages and privacy policies live in a separate **private**
repository and are not published here.*
