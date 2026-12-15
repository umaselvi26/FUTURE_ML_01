# FUTURE_ML_01
# Sales & Demand Forecasting for Businesses

**Future Interns – Machine Learning Internship | Task 1 (FUTURE_ML_01)**

Forecasting daily sales revenue of an online retail business using historical transaction data, time-based feature engineering and regression models.

## Project Overview

A retailer needs to know how much it will sell in the coming weeks so it can plan stock and staffing. In this project I cleaned a year of real transaction data, built time-based features, compared three regression models, analysed the errors and produced a 30-day sales forecast.

## Dataset

- **Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Content:** Transactions of a UK-based online retailer, 01 Dec 2010 to 09 Dec 2011
- **Columns used:** InvoiceNo, Quantity, InvoiceDate, UnitPrice, Country, Description
- **Currency:** All revenue values are in British Pounds (£)
- The dataset file is not included in this repo because of its size. Download it from the link above and place `Online Retail.xlsx` next to the notebook.

## Approach

1. **Data cleaning**
   - Removed duplicate rows
   - Removed cancelled invoices (InvoiceNo starting with `C`)
   - Removed rows with zero or negative Quantity / UnitPrice
   - Created `Revenue = Quantity × UnitPrice`
2. **Daily aggregation:** total revenue per day, with closed days filled as 0
3. **Time-based feature engineering**
   - Calendar features: day of week, day, month, week of year, weekend flag
   - Lag features: 1, 7, 14 and 28 days
   - Rolling averages: 7-day and 28-day (shifted by one day to avoid data leakage)
4. **Train / test split:** time-based, the last 60 days are used as the test set (no random split)
5. **Models:** Linear Regression, Random Forest, Gradient Boosting
6. **Evaluation:** MAE, RMSE and MAPE, plus residual and feature importance analysis
7. **Forecast:** recursive 30-day forecast using the best model retrained on all data

## Results!

| Model             | MAE (£)       | RMSE (£)      | MAPE (%) |
| **Random Forest** | **12,452.63** | **23,177.27** | 28.18    |
| Gradient Boosting | 13,719.48     | 24,587.49     | 29.44    |  
| Linear Regression | 15,074.15     | 25,688.22     | 26.54    |

Models were ranked by RMSE. Random Forest gave the lowest MAE and RMSE, so it was selected for the final forecast. Linear Regression has a slightly lower MAPE, but its absolute errors are larger.

### Visuals

![Monthly Sales](<img width="1087" height="527" alt="monthly_sales" src="https://github.com/user-attachments/assets/72be352d-49fc-4beb-9132-328390c5be4a" />)
![Actual vs Predicted](<img width="1301" height="502" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/6b51d294-fbcb-4ceb-b59c-c8c164e943b0" />)
![30-Day Forecast](<img width="1322" height="495" alt="forecast_30_days" src="https://github.com/user-attachments/assets/5854094f-c5f4-4215-990e-b0a2ecb73bd0" />)

### Power BI Dashboard

![Dashboard](<img width="1163" height="650" alt="Screenshot 2026-12-15 124634" src="https://github.com/user-attachments/assets/54916354-c94a-4432-8b99-08fdcda17c3e" />)

The forecast output (`sales_forecast_output.csv`) was imported into Power BI to build a business-friendly dashboard with actual vs forecast trends and key metrics.

## Business Insights

- **Peak period:** November 2011 had the highest revenue (£1.50M), followed by October (£1.15M) and September (£1.06M). These three months contribute about 34.9% of total revenue.
- **Weekday pattern:** Tuesday (£41K average) and Thursday (£40.7K) are the strongest days. There are no sales on Saturdays, and Sunday is low at about £15K.
- **Forecast:** the model forecasts about £2.93M for the next 30 days compared with £1.69M in the last 30 days. This looks optimistic, because recursive forecasting can drift upward and the data covers only one year (no previous December-January to learn from), so it should be treated as an indicative trend, not an exact value.
- **Model accuracy:** Random Forest is on average about £12.5K off per day (MAE) with a MAPE of about 28% on very volatile daily data.
- **Recommendation:** plan stock and staffing ahead of the September-November peak, schedule operations around the Tuesday/Thursday demand, and use the forecast only for short-term planning.
  
## Limitations

- Only about one year of data, so yearly seasonality cannot be learned properly
- Daily sales are highly volatile (a few large orders create spikes), which keeps MAPE high
- The last month in the dataset (Dec 2011) is incomplete
- Future improvements: weekly forecasting, SARIMA / Prophet, hyperparameter tuning with `TimeSeriesSplit`

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook, Power BI

## How to Run

```bash
git clone https://github.com/umaselvi26/FUTURE_ML_01.git
cd FUTURE_ML_01
pip install -r requirements.txt
jupyter notebook
```

Place `Online Retail.xlsx` in the same folder, open `FUTURE_ML_01_Sales_Forecasting.ipynb` and run all cells.

## Repository Structure

```
FUTURE_ML_01/
├── FUTURE_ML_01_Sales_Forecasting.ipynb
├── sales_forecast_output.csv
├── dashboard.png
├── images/
├── requirements.txt
└── README.md
```

---

*Internship project by Uma | Future Interns – Machine Learning*
