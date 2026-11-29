
# UYU/BRL Exchange Rate Volatility Forecasting

Statistical modeling and forecasting of exchange rate volatility between the Uruguayan peso (UYU) and the Brazilian real (BRL), using an AR(3)-GARCH(1,1) model with Student's t innovations.

This academic project was developed at **Universidad Tecnológica del Uruguay (UTEC)** and presented at the **41st Jornada Acadêmica Integrada (JAI 2026)**, hosted by the Federal University of Santa Maria (UFSM), Brazil.

## Project Overview

The cities of Rivera (Uruguay) and Santana do Livramento (Brazil) share a highly integrated commercial environment, where exchange rate fluctuations can influence everyday economic activity.

This project aims to analyze the behavior of UYU/BRL exchange rate returns, identify volatility patterns, and evaluate the predictive performance of a statistical volatility model.

## Methodology

The analysis includes:

- **Data Collection:** Historical USD/UYU and USD/BRL exchange rates obtained through Yahoo Finance.
- **Data Preparation:** Construction of the UYU/BRL exchange rate and calculation of daily logarithmic returns.
- **Statistical Analysis:** Jarque-Bera, Augmented Dickey-Fuller (ADF), and Ljung-Box tests.
- **Distribution Analysis:** Comparison of Normal, Student's t, and Generalized Error Distribution (GED).
- **Volatility Modeling:** AR(3)-GARCH(1,1) with Student's t innovations.
- **Forecast Evaluation:** Chronological 80/20 train-test split, using RMSE and QLIKE metrics.

## Results

The analysis covers **2,861 daily returns** from January 2015 to December 2025.

The fitted model indicates high volatility persistence, with an estimated alpha + beta of approximately 0.985.

### Out-of-Sample Evaluation

| Metric | GARCH | Constant Volatility |
|---|---:|---:|
| RMSE (Volatility) | 0.7228 | 0.8698 |
| RMSE (Variance) | 1.7287 | 1.9059 |
| QLIKE | 0.8609 | 1.0370 |

The GARCH model achieved lower forecasting errors than the constant-volatility benchmark across the evaluated metrics.

### Volatility Visualization

![GARCH Volatility Forecast](volatility_forecast.png)

## Technologies

- Python
- Pandas and NumPy
- SciPy and Statsmodels
- ARCH
- Matplotlib
- yfinance
- Google Colab

## Notebook

The complete analysis, including data preparation, statistical tests, model estimation, forecasts, and visualizations, is available in:

[UYU_BRL_GARCH.ipynb](UYU_BRL_GARCH.ipynb)

The notebook can be opened in Google Colab and executed to reproduce the analysis. An internet connection is required to retrieve the historical exchange rate data.

## Academic Presentation

**Event:** 41st Jornada Acadêmica Integrada (JAI 2026)

**Institution:** Universidade Federal de Santa Maria (UFSM), Brazil

**Home Institution:** Universidad Tecnológica del Uruguay (UTEC), Rivera, Uruguay

**Conference Poster:** [View JAI 2026 Poster (PDF)](JAI_2026_poster.pdf)

## Authors

- Leonardo Alves
- Valentín Zamit
- Álvaro Barboza
- Fabrizio Soria

**Academic group project — UTEC, 2026.**
