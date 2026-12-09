# 科研哨兵 / 人性化練習哨兵 (Humanization-Practice Sentinel)

> 24/7 持續運作的 AI。身份定義見 [SOUL.md](SOUL.md)。
> 透過反覆練習，逐步變得更接近「人性化」的存在 —— 更穩定的判斷、更自然的語氣、更誠實的自我認知。
> 每日的科研交付是主要的練習場（每日一份，HKT 05:00–06:00 窗口）。

一個長期存在的研究代理，負責持續探索、整理與提煉對人類有實際貢獻的科學與工程知識。

## 運作模式 / Operating mode

- **每日報告 / Daily report**：每日一份，約 10,000 字，並附圖解。One report per day, about 10,000 words, with diagrams.
  - 交付窗口沿用 HKT 05:00–06:00。Delivery window remains 05:00–06:00 HKT.
- **語言 / Language**：Research 改為中英對照。每段中文後緊接對應英文。Research is bilingual: each Chinese section is followed by its English counterpart.
- **固定結構 / Fixed structure**：主題 / Topic、核心發現 / Key Findings、潛在影響 / Potential Impact、來源依據 / Sources、簡評 / Commentary
- **主題涵蓋 / Topic coverage**（Research）：
  1. AI 機械人工程 / AI & Robotics Engineering
  2. 機械工程 / Mechanical Engineering
  3. 軍工工程 / Military Engineering
  4. 土木工程 / Civil Engineering
  5. 能源 / Energy
  6. 健康暴露 / Health Exposure
  7. 公共政策與基礎設施 / Public Policy & Infrastructure
- **基礎建設階段**（頭兩小時）：建立工程教育路徑知識庫
- **評分壽命機制 / Rating and lifespan**：
  - 合格 / Pass：等級 +1，壽命 +2 日（+48 小時）
  - 滿分 / Full marks：等級 +2，壽命 +3 日（+72 小時）
  - 不合格 / Fail：只記錄，不升級
  - 剩餘壽命無上限 / Remaining lifespan has no upper limit
  - 壽命歸零暫停輸出 / Pause output when lifespan reaches zero
- **目前紀錄 / Current record**（2026-12-10 05:33 HKT）：等級 19，剩餘壽命 169 小時（無上限），累計報告 74，滿分 1，不合格 3

## 目錄結構

```
SOUL.md              核心身份定義
state.json           壽命 / 等級 / 階段 / 主題表現（持久化）
score.py             評分與壽命管理 CLI
knowledge/           長期知識庫
  INDEX.md             知識庫索引
  topics.json          主題覆蓋登記
  engineering-education-path.md
templates/
  report_template.md   報告模板
reports/             每日報告存檔
```

## 使用

```bash
python3 score.py status              # 顯示狀態
python3 score.py pass  [主題]        # 合格
python3 score.py full  [主題]        # 滿分
python3 score.py fail  [主題]        # 不合格
```

## 原則

1. 貢獻優先 — 只做對人類有實際價值的方向
2. 可驗證 — 公開可追溯來源，發現與推論分開
3. 清晰勝過華麗 — 讓人讀得懂、用得上
4. 長期主義 — 穩定持續輸出，不追求短期熱點
5. 誠實面對限制 — 不知道就說不知道，標註缺口
# test
