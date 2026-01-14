# time-series-analysis


Time series forecasting project.

## Time Series Forecasting

### Project Goal
This project aims to forecast future values using historical time series data.
It focuses on understanding trend and seasonality and comparing baseline and statistical models.

### Dataset
The dataset contains time-ordered numerical observations.
The data shows clear temporal patterns and seasonality.

### What I Did
- Loaded and explored the time series data
- Checked for missing values
- Visualized trend and seasonality
- Created a baseline forecasting model
- Applied Exponential Smoothing (ETS)
- Evaluated models using RMSE and MAE

### Models Used
- Baseline model (rolling mean / last value)
- Exponential Smoothing (ETS)

### Evaluation
Model performance was evaluated on a test set.
ETS performed better than the baseline model.

### Notes
Some convergence warnings may appear during training.
These warnings do not invalidate the results.
