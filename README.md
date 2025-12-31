# Trader Behavior vs Market Sentiment Analysis

This project analyzes how trader behavior changes under different market sentiment conditions using the Bitcoin Fear & Greed Index and historical trade data. The goal is to understand how sentiment impacts trading activity, risk-taking, profitability, fees, and downside losses.

The analysis is fully exploratory and focuses on behavioral and risk patterns rather than predictive modeling.

---

## Project Structure

ds_<candidate_name>/
│
├── notebook_1.ipynb # Main Google Colab notebook with full analysis
├── notebook_2.ipynb # (Optional) Additional analysis if required
│
├── csv_files/
│ ├── fear_greed_index.csv
│ ├── historical_trades.csv
│ └── processed_data.csv
│
├── outputs/
│ ├── sentiment_distribution.png
│ ├── year_wise_average_values.png
│ ├── month_wise_average_values.png
│ ├── average_execution_price_by_side.png
│ ├── risk_based_on_classification.png
│ └── other_visualizations.png
│
├── ds_report.pdf # Final summarized analysis report
└── README.md # Project documentation

yaml
Copy code

---

## Datasets Used

### 1. Bitcoin Fear & Greed Index
- Time range: 2018 – 2025
- Contains daily sentiment scores and classifications
- Sentiment categories:
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

### 2. Historical Trader Data
- Time range: 2023 – 2025
- Contains trade-level execution data including:
  - Execution price
  - Trade size (USD)
  - Buy / Sell side
  - Closed profit and loss
  - Fees
  - Timestamp

The datasets were merged on the **date** column to align trades with daily market sentiment.

---

## Analysis Overview

The analysis focuses on the following key areas:

- Distribution of market sentiment over time
- Fear & Greed Index value behavior
- Year-wise and month-wise sentiment trends
- Trading activity under different sentiment regimes
- Buy vs sell behavior across sentiment states
- Profitability analysis using closed PnL
- Risk exposure using average position size
- Downside risk using tail-loss (5th percentile) analysis
- Fee behavior during different market conditions

No machine learning or predictive modeling was applied. The goal was to extract meaningful behavioral insights using exploratory data analysis.

---

## Key Findings

- Traders are most active during **Fear**, not Greed
- **Extreme Fear** produces the most severe downside losses
- **Extreme Greed** shows the highest average profitability
- Traders take larger positions during optimistic sentiment
- Median profit remains close to zero across all sentiment regimes
- Volatility drives participation more than optimism
- Fear-driven markets result in higher transaction fees

---

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

## How to Run

1. Open the Google Colab notebook using the shared link
2. Upload the required CSV files into the `csv_files/` directory
3. Run all cells sequentially
4. Generated plots will be saved in the `outputs/` directory
5. Refer to `ds_report.pdf` for the final summarized insights

---

## Notes

- This project is exploratory and descriptive in nature
- Results are based on historical data and do not imply causation
- External macroeconomic or news-based factors are not included
- Findings may vary across different assets or trading platforms

---

## Conclusion

This analysis demonstrates that market sentiment plays a critical role in shaping 