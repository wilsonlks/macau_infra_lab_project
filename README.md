# Macau Hotel & Casino Operational Data Platform

**澳門酒店 / 賭場運營數據監控與分析平台**  
（Infra + Data 整合實戰專案）

這是我從 IT PM 轉型 Infrastructure Engineer 的核心個人作品集，目標是同時掌握**基礎設施穩定性**與**業務數據處理能力**，完全對應澳門酒店/賭場 Infra 團隊的需求。

## 專案目標
- 搭建高可用、網絡隔離、安全合規的 Infra 環境
- 實現業務數據自動收集、清洗、儲存與視覺化
- 練習完整的 IT 數據處理流程（Log → ETL → Database → Dashboard）

## 技術棧

**Infra 部分**：
- Amazon Linux 2023
- Docker + Docker Compose
- Prometheus + Grafana 監控系統
- Linux Network Namespace、Firewalld、Nginx Load Balancer

**Data 部分**：
- 模擬酒店業務數據產生（訂房、博彩交易、會員消費）
- Log 收集與解析
- Python ETL 腳本（資料清洗、統計、警報）
- MySQL 資料庫
- Grafana 業務儀表板

## 專案結構
macau_infra_lab_project/
├── docs/              # 學習筆記、復盤、面試話術
├── scripts/           # Shell + Python 自動化腳本
├── docker/            # Dockerfile 與 docker-compose
├── monitoring/        # Prometheus + Grafana 配置
├── configs/           # 各種設定檔
├── data/              # 模擬業務數據與 log 檔案
├── database/          # 資料庫初始化腳本
├── screenshots/       # 實驗截圖與 Grafana 大盤
└── README.md
text## 目前進度
- [x] Docker 基礎操作與容器生命週期
- [ ] Volume 資料持久化
- [ ] 網絡隔離與防火牆實戰
- [ ] Prometheus + Grafana 監控部署
- [ ] Python ETL 資料處理腳本
- [ ] MySQL 資料庫整合
- [ ] 完整業務儀表板

**Made with ❤️ for Macau hospitality industry infra + data career transition.**

