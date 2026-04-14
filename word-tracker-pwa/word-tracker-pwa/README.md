# Word Tracker PWA — 安裝說明

## 什麼是 PWA？
PWA（漸進式網頁應用）可以安裝到桌面或手機主畫面，用起來像原生 App，**支援離線使用**。

---

## 安裝步驟

### 方法一：使用 GitHub Pages（推薦，免費）

1. 前往 [github.com](https://github.com) 註冊/登入
2. 點右上角「+」→「New repository」
3. 名稱填 `word-tracker`，勾選「Public」，按「Create repository」
4. 將此資料夾內所有檔案上傳（拖曳到 GitHub 頁面）
5. 進入 Settings → Pages → Source 選「Deploy from a branch」→ Branch 選「main」→ Save
6. 約 1 分鐘後，網址會是：`https://你的帳號.github.io/word-tracker/`

### 方法二：本機直接使用（最快）

需要一個簡單的本機伺服器（直接開 HTML 檔案 PWA 功能會受限）：

```bash
# 如果有安裝 Python
cd word-tracker-pwa
python3 -m http.server 8080

# 然後在瀏覽器開啟
# http://localhost:8080
```

---

## 在各裝置安裝 App

### iPhone / iPad（Safari）
1. 用 Safari 開啟網址
2. 點底部「分享」按鈕（方框加箭頭）
3. 選「加入主畫面」→ 點「新增」
4. 主畫面出現 Word Tracker 圖示，點即可開啟

### Android（Chrome）
1. 用 Chrome 開啟網址
2. 點右上角三點選單
3. 選「新增到主畫面」或「安裝應用程式」

### Windows / Mac（Chrome / Edge）
1. 用 Chrome 或 Edge 開啟網址
2. 網址列右側出現安裝圖示（顯示器+箭頭）
3. 點擊並確認安裝
4. 桌面出現 Word Tracker 捷徑

---

## 功能說明

| 功能 | 說明 |
|------|------|
| 上傳檔案 | 支援 TXT、PDF、DOCX、DOC、MD |
| 拖曳上傳 | 直接拖曳檔案到上傳區 |
| 貼入文本 | 貼上任意英文段落 |
| 點擊單字 | 加入記憶庫，同一單字累計次數 |
| 清除文本 | 清除已載入的文章 |
| 記憶庫排序 | 依字母 A–Z 或次數排序 |
| 匯出 CSV | 下載單字+次數表格 |
| 複製清單 | 一鍵複製到剪貼簿 |
| 離線使用 | 安裝後可完全離線使用 |
| 記憶保留 | 關閉後重開，文本與記憶庫自動恢復 |

---

## 檔案結構

```
word-tracker-pwa/
├── index.html      ← 主程式
├── manifest.json   ← PWA 設定
├── sw.js           ← Service Worker（離線快取）
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md       ← 本說明文件
```
