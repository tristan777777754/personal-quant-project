# Equity Return Prediction & Volatility Modelling

A quantitative finance project that investigates whether common technical indicators can predict next-day SPY returns, and uses ARIMA-GARCH models to capture volatility clustering in financial markets.

---

## Project Objective

This project was built to simulate a real quant research workflow using historical market data. The goals were:

- Collect and clean financial time series data
- Test whether common technical indicators have predictive power for next-day returns
- Build and evaluate return prediction models using Ridge and Lasso regression
- Model and forecast volatility using ARIMA and GARCH
- Backtest a simple signal-based trading strategy
- Compare strategy performance with a buy-and-hold benchmark

---

## Dataset

- **Asset:** SPY (S&P 500 ETF)
- **Period:** 2019-01-01 to 2024-12-31
- **Frequency:** Daily
- **Source:** Yahoo Finance via `yfinance`

Two CSV files are included:
- `data/SPY_raw.csv` — raw OHLCV data
- `data/features.csv` — engineered feature matrix
---
`markdown
## Project Structure
text
PQP/
├── data/
│ ├── SPY_raw.csv
│ └── features.csv
├── notebooks/
│ ├── 01_data_collection.ipynb
│ ├── 02_eda.ipynb
│ ├── 03_stationarity.ipynb
│ ├── 04_features.ipynb
│ ├── 05_return_model.ipynb
│ ├── 06_volatility_model.ipynb
│ └── 07_strategy.ipynb
├── report/
│ └── project_plan.docx
├── README.md
├── requirements.txt
└── .gitignore
---

## Methodology

### 1. Data Collection
Downloaded daily SPY price data from Yahoo Finance and visualised major market regimes including:
- COVID crash (2020)
- Rate hike shock (2022)
### 2. Exploratory Data Analysis
Calculated daily log returns and analysed their statistical behaviour:
- return distribution
- rolling volatility
- cross-asset correlation heatmap

Key findings:
- returns are not normally distributed
- returns show fat tails and negative skew
- gold (GLD) has low correlation with equities

### 3. Stationarity Testing
Used the Augmented Dickey-Fuller (ADF) test to compare:
- raw closing prices
- log returns

Key result:
- raw prices were **non-stationary**
- log returns were **stationary**

This justified using returns rather than prices in all subsequent modelling.

### 4. Feature Engineering
Constructed technical and statistical features from market data:

**Trend features**
- SMA_5, SMA_20
- EMA_12, EMA_26
- MACD
- Price_vs_SMA20

**Momentum features**
- RSI_14
- Return_1, Return_2, Return_5, Return_10

**Volatility features**
- RollingVol_10, RollingVol_20
- Bollinger Band Width

**Volume feature**
- Volume_change

Target variable:
- next-day return
### 5. Return Prediction Models
Built Ridge and Lasso regression models to predict next-day SPY returns.

Evaluation metrics:
- RMSE
- R² Score
- Directional Accuracy

Key result:
- Lasso regularisation reduced all coefficients to zero under the best cross-validated alpha
- This suggests the selected public technical indicators had little stable predictive power for next-day returns
- The result is consistent with the Efficient Market Hypothesis

### 6. ARIMA-GARCH Volatility Modelling
Used ACF/PACF plots to specify an ARIMA(1,0,1) model on returns, then fitted GARCH(1,1) to the residuals.

Key findings:
- ARIMA captured the mean structure in returns
- residual diagnostics showed significant heteroskedasticity
- GARCH successfully captured volatility clustering and persistence
- the model clearly identified major volatility spikes during COVID and the 2022 rate-hike period

### 7. Strategy Backtest
Converted model predictions into a basic signal-based strategy:

- predict positive return → long SPY
- predict negative return → move to cash

Compared against a buy-and-hold SPY benchmark.
Key findings:
- the strategy underperformed buy-and-hold in a strong bull market
- however, it produced lower maximum drawdown
- this highlights the trade-off between return and risk control

---

## Key Results

### Return Prediction
- Public technical indicators showed limited predictive power for next-day SPY returns
- The Lasso model selected no stable features under optimal regularisation
- This is a realistic and honest result for a liquid and efficient market like SPY
### Volatility Modelling
- GARCH(1,1) successfully captured volatility clustering
- volatility persistence was high (`alpha + beta ≈ 0.96`)
- the model identified both shock response and slow mean reversion in volatility

### Strategy Evaluation
- Strategy underperformed buy-and-hold on total return
- Strategy achieved lower maximum drawdown
- Sharpe ratio remained positive, but lower than buy-and-hold

---

## Main Takeaways

This project demonstrates that:
- raw asset prices should not be modelled directly without stationarity checks
- commonly used technical indicators offer little reliable short-term alpha in a highly liquid market
- volatility modelling is more informative than return prediction in efficient markets
- GARCH provides a practical framework for modelling market stress and volatility persistence
- a strategy can reduce downside risk without outperforming on total return

---

## Technologies Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- yfinance
- curl_cffi
- scikit-learn
- statsmodels
- arch
- Jupyter Notebook

---

## How to Run

### 1. Install dependencies
bash
pip install -r requirements.txt
### 2. Open the notebooks
Run the notebooks in order:

1. `01_data_collection.ipynb`
2. `02_eda.ipynb`
3. `03_stationarity.ipynb`
4. `04_features.ipynb`
5. `05_return_model.ipynb`
6. `06_volatility_model.ipynb`
7. `07_strategy.ipynb`

---

## Limitations
This project is intentionally simplified for research and educational purposes.

Limitations include:
- only one primary asset (SPY) was modelled
- no transaction costs or slippage were included
- no short-selling was allowed in the strategy
- only daily frequency data was used
- only standard technical indicators were tested
- Lasso/Ridge are linear models and may miss non-linear structure

---

## Future Improvements
Potential extensions:
- include macroeconomic features (VIX, interest rates, CPI, bond yields)
- test non-linear models such as Random Forest or XGBoost
- compare multiple asset classes
- add transaction costs and realistic execution assumptions
- build a volatility-targeting strategy using GARCH forecasts

---

## Disclaimer

This project is for educational and research purposes only.
It does not constitute financial advice or a production-ready trading system.