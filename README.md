# 🌾 FoodSight PH - Filipino Food Price Forecasting System

AI-powered forecasting dashboard for monitoring Filipino food prices using Time Series Regression (SARIMAX & XGBoost models).

## 📋 Project Overview

This system provides 12-month price forecasts for 20 key Filipino commodities using state-of-the-art time series models. It features:

- **Dual-Model Architecture**: Automatically selects best performer (SARIMAX vs XGBoost) per commodity
- **Real-time Forecasting**: Generates predictions with confidence intervals
- **Interactive Dashboard**: React-based UI with comparative and seasonal analysis
- **Risk Assessment**: Automatic price spike/drop alerts

---

## 🏗️ Architecture

```
Python Backend (Data Processing & ML)
         ↓
   JSON Generation Script
         ↓
React Frontend (Visualization)
```

### Tech Stack

**Backend:**
- Python 3.8+
- pandas, numpy
- scikit-learn
- XGBoost
- pmdarima (SARIMAX)
- joblib

**Frontend:**
- React 18
- Vite
- Tailwind CSS
- Recharts
- Lucide Icons

---

## 🚀 Quick Start

### 1. Prerequisites

```bash
# Install Python dependencies
pip install -r requirements.txt

# Install Node.js dependencies
cd client
npm install
```

### 2. Generate Dashboard Data

The React app requires pre-generated forecast data:

```bash
# From project root
python scripts/generate_json.py
```

This script:
- Loads all trained models from `models/`
- Processes historical price data
- Generates 12-month forecasts
- Outputs to `client/public/dashboard_data.json`

**Expected Output:**
```
🚀 Starting JSON generation for React dashboard

📂 Loading datasets...
✅ Loaded data: 45000+ price records, 120 exog records

📊 Processing: Rice (regular, milled)
   ✅ Loaded: SARIMAX
   📈 Forecast complete | MAPE: 4.23%

📊 Processing: Tomatoes
   ✅ Loaded: XGBoost
   📈 Forecast complete | MAPE: 6.15%

...

✅ SUCCESS! Generated data for 20 commodities
📁 Saved to: client/public/dashboard_data.json
```

### 3. Run the Dashboard

```bash
cd client
npm run dev
```

Visit `http://localhost:5173`

---

## 📊 Data Pipeline Explained

### Input Files

| File | Description |
|------|-------------|
| `wfp_food_prices_phl (main).csv` | Historical price data from WFP |
| `sarimax_final_training_data_complete_updated.csv` | Economic indicators (inflation, oil prices) |
| `philippines_complete_imputed_smart.csv` | Climate & supply data (typhoons, production indices) |

### Exogenous Variables

The models use 47+ external factors:

**Economic Indicators:**
- Global Wheat Price Index (GWPI)
- YoY Inflation Rate
- Brent Crude Oil (USD)
- USGC Diesel Prices

**Climate Data:**
- Oceanic Niño Index (ONI)
- Western Pacific SST
- Typhoon frequency by region
- Humidity levels

**Supply Metrics:**
- Per-capita supply (rice, corn, pork, chicken, fish, etc.)
- Production indices

### Model Selection Logic

```python
# models/naming convention:
Commodity_WINNER_ModelType.joblib

Examples:
- Rice_(regular,_milled)_WINNER_SARIMAX.joblib
- Tomatoes_WINNER_XGBoost.joblib
```

The system automatically:
1. Cleans commodity name (removes spaces/special chars)
2. Finds matching model file
3. Detects model type (SARIMAX vs XGBoost)
4. Applies appropriate forecasting logic

---

## 🔍 Key Components

### 1. JSON Generation Script (`scripts/generate_json.py`)

**Critical Functions:**

```python
def run_live_forecast(model, y_hist, X_hist, steps=12):
    """
    Smart wrapper that handles both SARIMAX and XGBoost:
    
    - XGBoost: Recursive forecasting with feature engineering
    - SARIMAX: Native multi-step forecasting with exogenous vars
    
    Returns: predictions, confidence intervals, future dates
    """
```

```python
def create_ml_features_single_row(current_price, past_prices, exog_row):
    """
    Creates XGBoost features for recursive forecasting:
    - Price_Lag_1, _2, _3, _6, _12
    - Price_Rolling_Mean_3
    - Price_Rolling_Std_3
    """
```

### 2. React Dashboard (`client/src/components/Dashboard.jsx`)

**Features:**

- **Forecast Tab**: 12-month trajectory with confidence bands
- **Compare Tab**: Side-by-side commodity comparison
- **Seasonal Tab**: Monthly price cycle analysis
- **Export**: CSV download of forecasts

### 3. Chart Components

**ForecastChart.jsx:**
- Combines 2 years of historical data + 12-month forecast
- Gradient fills for visual distinction
- Interactive tooltips with confidence intervals
- Reference line at last actual price

**ComparativeChart.jsx:**
- Dual-line chart for price trends
- Automatic date alignment
- Useful for correlation analysis

**SeasonalChart.jsx:**
- Calculates monthly averages from historical data
- Identifies peak/low seasons
- Helps predict typical price cycles

---

## 📈 Understanding the Forecasts

### Confidence Intervals

The shaded area represents 95% confidence:

- **SARIMAX**: Statistical confidence from model residuals
- **XGBoost**: Approximated as ±5% (can be improved with quantile regression)

### Risk Assessment

| Change | Classification | Action |
|--------|----------------|--------|
| > +5% | 🔴 Critical | Monitor supply, consider imports |
| -2% to +5% | 🟡 Stable | Normal market conditions |
| < -2% | 🟢 Favorable | Potential oversupply |

### Model Accuracy (MAPE)

Mean Absolute Percentage Error measures forecast reliability:

- **< 5%**: Excellent
- **5-10%**: Good
- **10-15%**: Acceptable
- **> 15%**: Needs improvement

---

## 🔧 Troubleshooting

### Issue: "Data not available for [commodity]"

**Solution:**
```bash
# Regenerate JSON
python scripts/generate_json.py

# Check if model exists
ls models/ | grep "Commodity_Name"
```

### Issue: "Model not found"

**Cause:** Model filename doesn't match commodity name

**Fix:** Check `find_model_file()` logic in `generate_json.py`

### Issue: Forecast values are zero

**Cause:** Model prediction failed

**Debug:**
```python
# In generate_json.py, add:
try:
    preds, conf_int, dates = run_live_forecast(...)
    print(f"Sample predictions: {preds[:3]}")
except Exception as e:
    print(f"Detailed error: {e}")
    import traceback
    traceback.print_exc()
```

---

## 🎯 Future Improvements

### Backend
- [ ] Real-time model retraining pipeline
- [ ] Ensemble models (SARIMAX + XGBoost hybrid)
- [ ] Uncertainty quantification for XGBoost
- [ ] API endpoint for on-demand forecasting

### Frontend
- [ ] Historical forecast accuracy dashboard
- [ ] Multiple time horizons (1, 3, 6, 12, 18 months)
- [ ] Custom date range selection
- [ ] Regional filtering (Luzon, Visayas, Mindanao)
- [ ] Email/SMS alerts for price spikes

### Features
- [ ] Scenario analysis (what-if oil prices spike)
- [ ] Automated report generation (PDF)
- [ ] Multi-language support (Tagalog)

---

## 📝 Data Sources

- **World Food Programme** (Price Data)
- **Philippine Statistics Authority** (Production Data)
- **NOAA** (Climate Indices)
- **World Bank** (Economic Indicators)

---

## 📄 License

This project is for educational/research purposes. Please cite appropriately if using for academic work.

---

## 🤝 Contributing

Found a bug? Have suggestions? Open an issue or submit a pull request!

---

## 📧 Contact

For questions about the forecasting methodology or data pipeline, please open an issue in this repository.

---

**Last Updated:** 2025-01-01
**Version:** 2.0