# Wafer Shipping Report Automation

## 專案簡介
本專案是一套晶圓出貨報表自動化流程，主要用於接收 wafer 任務、整合多個資料來源、產出原始與摘要檔案，並最終彙整成 Shipping Report 與壓縮交付檔。

整體流程涵蓋：
- 接收 RabbitMQ 任務訊息
- 建立待處理 wafer 清單
- 串接多個資料庫與檔案來源
- 自動產出 raw / summary / EPI 檔案
- 彙整出貨報表並打包 ZIP

---

## 專案目標
此專案目的在於將原本分散且仰賴人工操作的晶圓資料整理流程自動化，提升以下效率：
- 降低人工整理報表時間
- 減少檔案遺漏與手動錯誤
- 建立可重複執行的標準化流程
- 加速出貨資料準備與交付

---

## 專案架構

### 1. `wafer.py`
負責接收 RabbitMQ queue 的任務訊息，將任務寫入 `lg_list.csv`，並標記為 `PENDING`，作為後續流程的輸入來源。

功能重點：
- 檢查 CSV 是否存在
- 驗證 RabbitMQ queue 是否為 durable
- 接收任務訊息並寫入待處理清單
- 使用手動 ack，避免訊息遺失

---

### 2. `rawdata.py`
為主要資料處理流程，讀取 `lg_list.csv` 中狀態為 `PENDING` 的 wafer，串接多個資料來源後，自動產出 raw、summary 與 EPI 檔案。

功能重點：
- 讀取待處理 wafer_id
- 從 PostgreSQL 查詢 EL / EPI 檔案路徑
- 從 Oracle 查詢 LASERMARK 與 Shipping 相關欄位
- 從 MySQL 取得 AOI yield 與 EL JSON 統計資料
- 解析 EL 檔案並進行欄位轉換
- 計算規格符合率
- 產出 raw.xlsx 與 summary.xlsx
- 複製 EPI rawdata
- 成功後自動將任務狀態更新為 `DONE`

---

### 3. `report.py`
負責最終報表彙整與檔案打包，將多個 summary 檔案整合進出貨報表，並複製對應 raw / EPI 檔案到指定資料夾，最後壓縮成 ZIP。

功能重點：
- 讀取多個 summary 檔案
- 將資料寫入 Shipping Report 模板
- 自動套用儲存格格式、底色、邊框與百分比格式
- 複製相關 EPI 與 RAW 檔案
- 建立桌面資料夾
- 自動壓縮成 ZIP 以利交付

---

## 流程說明
本專案的執行流程如下：

1. RabbitMQ 任務進入 queue  
2. `wafer.py` 接收訊息並寫入待辦清單  
3. `rawdata.py` 讀取待辦 wafer，查詢資料庫並產出 raw / summary / EPI  
4. `report.py` 整合 summary 與檔案，生成 Shipping Report 與 ZIP  

---

## 使用技術
- Python
- RabbitMQ
- PostgreSQL
- Oracle
- MySQL
- Pandas
- OpenPyXL

---

## 專案特色
- 多資料來源整合
- 任務佇列自動接收
- 晶圓資料處理流程標準化
- Excel 報表自動生成
- 檔案彙整與交付自動化

---

## 適用情境
本專案適合用於：
- 半導體製程資料整理
- 晶圓出貨報表製作
- 製造業資料流程自動化
- 需要整合多資料庫與檔案輸出的內部系統流程

---

## 
此專案作為資料整合、自動化流程與半導體資料應用之實作展示，重點呈現：
- Python 自動化能力
- 多資料庫整合能力
- 製程資料處理能力
- 報表流程設計與交付能力
