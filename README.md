Housing price analysis:

This project analyzes housing prices using the King County housing dataset. The work includes data cleaning, exploratory data analysis (EDA), and machine learning models for both price prediction and property classification.

Project objectives:

The project focuses on two tasks:

1. Predicting house prices using Linear Regression.
2. Classifying properties as above or below the median price using Logistic Regression.

Files:

- housing_ml_analysis.ipynb – Main notebook containing the complete analysis.
- housing.csv – Dataset used for the project.
- README.md – Project documentation.

Dataset information:

The dataset contains housing sales information from King County, Washington, USA. It includes details such as:

- Number of bedrooms and bathrooms
- Living area and lot size
- Floors and property condition
- Waterfront and view information
- Year built and renovation year
- Location details
- Sale price

Methodology:
Data preparation:

The following preprocessing steps were performed:

- Converted date information into useful time-based features.
- Removed columns that were not required for analysis.
- Handled missing values using median imputation.
- Removed invalid records.
- Reduced the impact of extreme outliers.
- Created additional features such as house age and renovation status.

Exploratory Data Analysis:

EDA was carried out to understand:

- Distribution of housing prices
- Relationships between features and price
- Correlations among numerical variables
- Differences across cities and property types

Machine Learning Models:

Linear Regression:

Used to estimate house prices based on property characteristics.

Evaluation metrics:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Logistic Regression:

Used to classify properties into high-value and standard-value categories.

Evaluation metrics:

- Accuracy
- ROC-AUC Score
- Confusion Matrix
- Classification Report

Key Observations:

- Living area is one of the strongest indicators of house price.
- Waterfront properties generally have higher prices.
- Better views and property condition are associated with increased value.
- Older houses tend to have slightly lower prices unless renovated.

Technologies Used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Conclusion:

This project demonstrates a complete machine learning workflow, starting from data preprocessing and analysis through model development and evaluation.
