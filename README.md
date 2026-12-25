# CarbonIQ — Carbon Market Intelligence Platform

**CarbonIQ** is an interactive web platform for tracking global carbon compliance markets, visualizing real-time and historical allowance prices, exploring automated 15-day AI price forecasts, and staying up to date with carbon policy and market news.

**Live Demo:** [carbon-iq-pi.vercel.app](https://carbon-iq-pi.vercel.app)

---

## Features

- **Live Market Dashboard** — Interactive price and candlestick/line charts powered by Chart.js and Yahoo Finance (`/api/yahoo`), supporting light and dark themes.
- **Multi-Market Coverage** — Tracks major carbon market benchmarks:
  - `CO2.MI` — EU ETS Carbon Allowances
  - `KCCA` — California Carbon Allowances (KraneShares CCA ETF)
  - `3060.HK` — Asia / China Carbon Futures ETF
- **15-Day AI Price Forecasts** — Automated time-series forecasting built with [Prophet](https://facebook.github.io/prophet/), displaying 15-day projected prices, validation MAPE accuracy metrics, and trend/seasonality indicators.
- **Relative Performance & Policy Tracker** — Compare carbon market performance side-by-side and follow key regulatory frameworks (EU ETS, Fit for 55, CBAM).
- **Carbon Market News Feed** — Curated real-time headlines covering carbon credits, permits, offsets, ETS, and cap-and-trade markets (`/api/news`).
- **CarbonIQ AI Copilot** — Built-in carbon market analyst chatbot powered by Google Gemini (`/api/chat`, using Gemini 1.5 Flash with automatic fallback to Gemini 1.5 Pro).
- **Educational Guides** — Dedicated Carbon Markets overview and AI Forecasting Explainer pages.

---

## Architecture & Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (ES6+), Chart.js, Luxon, `chartjs-chart-financial` |
| **Serverless API** | Vercel Serverless Functions (Node.js) — `api/yahoo.js`, `api/news.js`, `api/chat.js` |
| **ML Forecasting** | Python 3.10, Prophet, `yfinance`, `scikit-learn`, `pandas`, `numpy` |
| **Automation & Hosting** | GitHub Actions (daily scheduled forecasts), Vercel |

---

## Project Structure

```text
CarbonIQ/
├── .github/
│   └── workflows/
│       └── daily_forecast.yml   # Runs predict.py daily at 23:30 UTC and commits predictions.json
├── api/
│   ├── chat.js                  # Vercel serverless proxy for Gemini AI Copilot
│   ├── news.js                  # Vercel serverless proxy for GNews carbon market headlines
│   └── yahoo.js                 # Vercel serverless proxy for Yahoo Finance chart data
├── js/
│   ├── api.js                   # Frontend API helpers
│   ├── dashboard.js             # Dashboard charts and interactive panels
│   ├── main.js                  # Navigation, UI state, and theme handling
│   └── predictions.js           # Loads predictions.json and renders AI forecast charts
├── styles/
│   └── main.css                 # Application styling (dark & light mode)
├── index.html                   # Single-page application entry point
├── predict.py                   # 3-year historical fetch, 80/20 validation, & 15-day Prophet forecast
└── predictions.json             # Auto-generated daily forecast data consumed by the frontend
```

---

## Automated Daily Forecasting

The forecasting pipeline in [`predict.py`](predict.py) runs automatically every day at **23:30 UTC** via [`.github/workflows/daily_forecast.yml`](.github/workflows/daily_forecast.yml) (and can also be triggered manually via `workflow_dispatch`):

1. Downloads 3 years of daily closing prices from Yahoo Finance (`yfinance`) for `CO2.MI`, `KCCA`, and `3060.HK`.
2. Evaluates model accuracy using an **80% / 20% chronological train-test split** with Prophet (weekly and yearly seasonality enabled) and records the **Mean Absolute Percentage Error (MAPE)**.
3. Retrains Prophet on **100% of available historical data** and generates a **15-day forward price forecast**.
4. Writes the results to [`predictions.json`](predictions.json) and commits the update back to `main`.

---

## Local Development

### 1. Clone the repository

```bash
git clone https://github.com/thor-1933/CarbonIQ.git
cd CarbonIQ
```

### 2. Run the frontend & serverless API locally

Install the [Vercel CLI](https://vercel.com/docs/cli) so the `/api/*` serverless routes work locally alongside the static frontend:

```bash
npm i -g vercel
vercel dev
```

#### Environment Variables

Set the following environment variable in Vercel (or a local `.env` file when using `vercel dev`):

| Variable | Description |
| --- | --- |
| `GEMINI_API_KEY` | Google Gemini API key used by `/api/chat` for the CarbonIQ AI Copilot |

### 3. Run the forecasting script manually (optional)

```bash
pip install yfinance prophet scikit-learn pandas numpy
python predict.py
```

This regenerates `predictions.json` with the latest 15-day forecasts and validation MAPE scores.
