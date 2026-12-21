# 自然科學互動教具室（science-tools）

本資料夾為國小自然科學互動教學網頁的統一維護目錄，可同時用於：
- **GitHub Pages 線上教學網站**（電腦教室、學生平板透過網址直接開啟）
- **隨身碟本機開啟**（整包複製到隨身碟，雙擊最外層 `index.html` 即可從總目錄進入各單元）

## 資料夾結構

```text
science-tools/
├── index.html          ← 教具總目錄首頁（支援年級篩選）
├── README.md           ← 本說明檔
├── g5-seasons/         ← 五年級：春分、夏至、秋分、冬至互動模擬（活動 1）
│   └── index.html
├── g5-solar-system/    ← 五年級：太陽系八大行星探索儀（活動 2）
│   └── index.html
├── g5-planisphere/     ← 五年級：尋找北極星實戰 & 四季星空隨堂挑戰（活動 3，並外連翰林官方星座盤）
│   └── index.html
└── g5-variables/       ← 五年級：實驗變因大挑戰（變因大風吹、科學大法官、誰是秘密實驗）
    └── index.html
```

## 新增教具規範

1. 在 `science-tools/` 下新增簡短英文子資料夾（格式：`年級-主題`，例如 `g5-moon/`、`g6-weather/`）。
2. 將教具網頁存為該資料夾內的 `index.html`（並在上方導覽列加入返回首頁連結 `../index.html`）。
3. 在根目錄 `index.html` 的 `TOOLS` 清單中新增一筆教具卡片資訊。
4. 上傳或同步至 GitHub 倉庫，等待約 1 分鐘即完成網站更新。
