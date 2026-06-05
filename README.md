# TMA - True NY Midnight (00:00) Fixed — TradingView Indicator

A lightweight and precise session utility written in **Pine Script v5** for TradingView. It accurately plots the daily opening price at **00:00 EST/EDT (New York Midnight)** directly on your charts, a critical intraday benchmark used by ICT (Inner Circle Trader) and SMC (Smart Money Concepts) traders.

---

## 🌟 Key Features

### 1. True 00:00 New York Midnight Detection
* **Extended Session Fetching:** Uses TradingView's extended session ticker formatting (`session.extended`) to pull the exact midnight opening price, ensuring the level is accurate even on lower-timeframe charts where extended hours might distort traditional open indicators.
* **Intraday Bias Anchor:** Establishes the daily benchmark line. Intraday price action above the NY Midnight open indicates bullish accumulation/expansion, while price action below indicates bearish distribution/expansion.

### 2. Fully Customizable Visuals
* **Line Colors:** Custom color picker (defaults to white).
* **Line Thickness:** Adjust the line width (1 to 5 pixels) to fit your chart template.
* **Line Style Options:** Choose between **Solid (Düz)**, **Dashed (Kesik)**, or **Dotted (Noktalı)** styles.
* **Continuous Right Extension:** Automatically extends the active level to the right edge of the chart in real-time.

---

## ⚙️ Indicator Inputs Guide

### 1. Çizgi Görünüm Ayarları (Line Appearance)
* `Çizgi Rengi` (color.white) — Color of the Midnight level line.
* `Çizgi Kalınlığı` (2) — Width of the Midnight level line (1 to 5).
* `Çizgi Stili` ("Solid (Düz)") — Line pattern (Solid, Dashed, or Dotted).

---

## 📁 Repository Structure

```
TrueNYMidnight/
├── TrueNYMidnight.pine        # Open-source Pine Script v5 Indicator Source Code
└── README.md                  # Comprehensive Documentation & Inputs Guide
```

---

## 🛠️ How to Deploy on TradingView

1. Copy the entire contents of **`TrueNYMidnight.pine`** from this repository.
2. Open TradingView in your web browser.
3. Open any intraday chart (e.g., M1, M5, M15).
4. Click on **Pine Editor** at the bottom of the screen.
5. Paste the copied Pine Script, click **Save** (name the indicator "TMA - True NY Midnight").
6. Click **Add to chart** to display the NY Midnight level.

---

## ⚖️ License & Disclaimer

This project is intended for educational and portfolio demonstration purposes. Algorithmic trading and technical analysis involve substantial risk. Past performance does not guarantee future results.
