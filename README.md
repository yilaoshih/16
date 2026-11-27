# 新泰716線上聯絡簿｜GitHub Pages 前端入口

此公開 Repository 透過 **GitHub Pages** 提供靜態前端網頁與簡短網址：

- 對外網址：`https://yilaoshih.github.io/16/`
- 自動保留查詢參數（例如家長快速登入連結 `?s=...` 與網站嵌入預覽 `?embed=1`）。
- 網頁直接以無 Cookie 的 `fetch(..., { credentials: "omit" })` 呼叫 Google Apps Script JSON API 讀寫試算表，完全不受瀏覽器登入多個 Google 帳號或學校／企業 Workspace 帳號切換影響。
- 此 Repository 僅含靜態介面程式，不含任何試算表 ID、學生名單或班級私密資料；所有資料皆儲存在老師的 Google 試算表中。

## 若更換 Apps Script 部署網址

只要更新 [`index.html`](index.html) 中的 `GAS_EXEC_URL`，再 commit 與 `git push`，所有家長原本儲存的網址、QR Code 與嵌入預覽即會自動指向新部署。
