# mponline_a1_20jul
MPOnline Assignment 1 (20 July-21 July) 
Medical Insurance Cost Price Prediction using MLR
# Medical Insurance Cost Prediction using Multiple Linear Regression

## Objective
To develop a Multiple Linear Regression model that estimates medical insurance charges for customers based on their demographic and health-related attributes (Age, Sex, BMI, Children, Smoker status, and Region).

## Dataset Link
* **Kaggle Dataset:** [Medical Cost Personal Insurance Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)
*(Note: As per repository guidelines, the dataset file is not hosted directly in this repository to respect redistribution licenses).*

## Libraries Used
* **Pandas:** Data loading, manipulation, and preprocessing (one-hot encoding)
* **NumPy:** Numerical array computations
* **Scikit-Learn:** Train-test splitting, Multiple Linear Regression modeling, and evaluation metrics
* **Matplotlib & Seaborn:** Data visualization and plotting Actual vs. Predicted values

## Methodology
1. **Data Understanding:** Loaded the dataset, identified 3 numerical features, 3 categorical features, and the target variable (`charges`).
2. **Preprocessing:** Verified zero missing values and converted categorical variables using One-Hot Encoding (`pd.get_dummies` with `drop_first=True`).
3. **Data Splitting:** Partitioned the dataset into 80% training data and 20% testing data using a fixed random state.
4. **Model Training:** Developed and trained a Multiple Linear Regression model using Ordinary Least Squares.
5. **Evaluation:** Evaluated predictive performance using MAE, MSE, and R² Score, alongside graphical residual analysis.

## Results
* **Mean Absolute Error (MAE):** ~$4,181.19
* **Mean Squared Error (MSE):** ~$33,682,443.41
* **R² Score:** ~0.7836 (78.36% variance explained)

## Observations
* Observations added as markdown cells at the end of Jupyter notebook

## Conclusion
This project successfully implemented a Multiple Linear Regression model to predict customer medical insurance charges based on personal and health factors. The model demonstrated solid predictive capability with an R² score of ~0.78. Our key findings highlight that lifestyle choices and physical metrics significantly dictate healthcare costs. Specifically, smoking status emerged as the primary factor driving up insurance premiums, followed by age and Body Mass Index (BMI), whereas gender and residential region had comparatively minimal impact. A key limitation of using Multiple Linear Regression for this problem is its assumption of a strictly linear relationship between independent variables and insurance charges. In reality, medical costs often interact non-linearly (for instance, the exponential cost increase when a high BMI is paired with smoking), which causes the linear model to underperform when predicting complex, high-cost outlier cases.
