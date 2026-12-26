# Superstore Sales & Profit Analysis

Analysis of 9,994 order lines (5,009 orders) from the Superstore dataset, with a dashboard and a model that flags loss-making orders.

![Dashboard](images/dashboard.jpg)

## Key Insights
- Total sales: $2.30M, profit: $286K (12.47% margin).
- Furniture is the least profitable category ($18,451 profit on $742,000 sales).
- Tables is the biggest loss-making sub-category ($17,725 loss).
- Share of orders losing money by average discount: 0%: 0.0%, up to 20%: 10.9%, 20-40%: 63.6%, over 40%: 89.1%.

## Loss Prediction Model
Logistic Regression (balanced class weights), 80/20 stratified split.

| Metric (test set) | Value |
|---|---|
| Accuracy | 89.8% |
| Precision (loss) | 0.69 |
| Recall (loss) | 0.91 |

## Structure
- `data/`: dataset
- `notebooks/`: Python analysis and model
- `outputs/`: exported result tables
- `images/`: dashboard screenshot
- `dashboard/`: dashboard project file

## How to Run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook superstore_analysis.ipynb
```