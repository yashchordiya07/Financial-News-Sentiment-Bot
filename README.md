
# 🎯 Financial News Sentiment Predictor Bot

An AI-powered bot that performs **real-time market sentiment analysis** by reading and processing **live financial news headlines**. It automates one of the most time-consuming pre-market tasks for traders — gauging overall market mood — and provides a **quantitative sentiment score** to assist in trading decisions.

---

## 🧠 Overview

Traditional pre-market news analysis is **manual**, **slow**, and **biased**. Traders often spend hours reading articles to infer market sentiment, risking missed opportunities and emotional decision-making.

**Goal:** Build a **fast, objective, and scalable** method to derive actionable market sentiment from real-time financial news data.

---

## 🚀 Project Pipeline

### **1. Data Acquisition (Fetching Live News)**
- **Tools Used:** `requests`, `BeautifulSoup`, or a financial news API.
- Fetches **real-time financial headlines** for selected high-interest assets such as **Gold**, **Oil**, and **Tech Stocks**.
- Ensures the model always analyzes **the latest market-moving information**.

---

### **2. Sentiment Analysis (Model Application)**

Two complementary models are used for robust and accurate sentiment detection:

#### **FinBERT**
- Based on the **BERT** transformer architecture.
- Pre-trained on **financial texts**, enabling it to understand domain-specific language (e.g., “bearish,” “EPS miss,” “acquisition”).
- Produces context-aware sentiment scores (Positive / Negative / Neutral).

#### **VADER (Valence Aware Dictionary and sEntiment Reasoner)**
- A **lexicon-based** and **rule-based** sentiment model.
- Excellent at handling **short, social-style text** like news headlines or tweets.
- Used as a baseline or secondary validation layer.

**Process:**
Each incoming headline is passed through both models → scores are combined or averaged → final sentiment label is assigned.

---

### **3. Market Sentiment Score Generation**

- Aggregates all headline-level sentiment outputs.
- Optionally weights scores based on **source reliability** or **repetition**.
- Produces a **Daily Market Sentiment Score**:
  - 🟢 **Bullish**
  - 🔴 **Bearish**
  - ⚪ **Neutral**

This score is updated automatically throughout the day and provides traders a quick sentiment snapshot.

---

## 📈 Impact & Value

| Feature | Description |
|----------|-------------|
| ⚡ **Automation & Speed** | Instantly processes hundreds of news headlines, replacing hours of manual analysis. |
| 🎯 **Domain-Aware Accuracy** | FinBERT captures financial nuance, outperforming general NLP sentiment models. |
| 🧩 **Objective Decision Support** | Quantitative sentiment score adds discipline to discretionary or algorithmic trading. |
| 📊 **Scalability** | Can be extended to multiple asset classes, sectors, or languages. |

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** `pandas`, `numpy`, `requests`, `BeautifulSoup`, `transformers`, `torch`, `vaderSentiment`, `matplotlib`
- **Models:** FinBERT, VADER
- **Data Source:** Real-time financial news APIs (e.g., NewsAPI, Finnhub)
- **Output:** Daily sentiment score and optional dashboard/plot

---

## 📂 Project Structure

```
📁 financial-news-sentiment-bot
│
├── 📄 README.md                  # Project documentation
├── 📜 main.py                    # Main pipeline script
├── 📜 data_fetcher.py            # Fetches and cleans live news data
├── 📜 sentiment_model.py         # FinBERT + VADER sentiment scoring
├── 📜 aggregator.py              # Aggregates daily sentiment results
├── 📊 sentiment_output.csv       # Stores final sentiment results
└── 📁 assets/                    # Optional: sample data, screenshots, plots
```

---

## 📊 Example Output

| Date | Positive | Negative | Neutral | Market Sentiment |
|------|-----------|-----------|----------|------------------|
| 2025-10-25 | 56% | 28% | 16% | 🟢 **Bullish** |

---

## 📌 Future Enhancements

- Integrate **Twitter/X sentiment** for broader market signals.
- Build a **real-time dashboard** using Streamlit or Dash.
- Incorporate **price correlation models** (e.g., news impact on intraday volatility).
- Add **alert system** for sudden sentiment shifts.

---

## 💡 Key Learnings

- Implemented transformer-based NLP models in a real-world context.
- Learned to combine **lexicon-based** and **deep-learning-based** sentiment methods.
- Designed an **end-to-end data pipeline** for real-time financial analysis.

---

## 🤝 Contributions

Pull requests, suggestions, and feedback are welcome!
If you find this project useful, please ⭐ the repository and share it.

---

## 👤 Author

**Yash Chordiya**
📧 yashchordiya7.com
🌐 https://github.com/yashchordiya07
