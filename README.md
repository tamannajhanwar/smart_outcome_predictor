# 🎓 Smart Outcome Predictor – Ensemble Learning

## 📌 Project Overview

The **Smart Outcome Predictor** is a machine learning project that uses ensemble learning techniques to predict student course completion status and final scores.

The project explores different ensemble methods, including Bagging, Boosting, Voting, and Stacking, to compare their performance and identify the best-performing models for classification and regression tasks.

The main objective is to understand how combining multiple machine learning models can improve prediction accuracy, reduce errors, and produce more reliable results.

## 🎯 Project Objectives

- Understand the concepts and working principles of ensemble learning.
- Implement Bagging and Boosting techniques.
- Compare tree-based boosting algorithms.
- Implement Hard Voting and Soft Voting classifiers.
- Build Stacking Classifier and Stacking Regressor models.
- Evaluate and compare model performance.
- Identify the best-performing models for both prediction tasks.

## 📂 Dataset Description

The project uses the **Smart Outcome Predictor Dataset**, containing 5,200 student records.

The dataset includes information about:

- Student demographics
- Country and device information
- Educational background
- Course level and category
- Learning activity and engagement
- Quiz and assignment performance
- Attendance and time spent
- Course completion status
- Final score

### Target Variables

| Target Variable | Task | Description |
|---|---|---|
| `completion_status` | Classification | Predicts whether a student completes the course (0 or 1). |
| `final_score` | Regression | Predicts the student's final course score. |

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- XGBoost

## ⚙️ Project Workflow

### 1. Data Understanding and Preparation

- Loaded and explored the dataset.
- Checked missing values and duplicate records.
- Removed unnecessary columns such as `student_id` and `course_start_date`.
- Separated independent variables and target variables.
- Performed an 80:20 train-test split.
- Used stratified sampling for classification.
- Applied preprocessing using:
  - StandardScaler
  - KNNImputer
  - OneHotEncoder
  - ColumnTransformer

### 2. Bagging

Implemented:
- Bagging Classifier
- Bagging Regressor

Compared their performance with Decision Tree models to understand the impact of bootstrap aggregation.

### 3. Boosting Algorithms

Implemented and evaluated:

- AdaBoost
- Gradient Boosting
- LightGBM
- XGBoost

Also investigated the impact of different learning rates and numbers of estimators on Gradient Boosting performance.

### 4. Voting Ensembles

Implemented:

- Hard Voting Classifier
- Soft Voting Classifier

Compared their accuracy, precision, recall, F1 Score, and ROC-AUC.

### 5. Stacking Ensembles

Implemented:

**Stacking Classifier**
- Base Models: Logistic Regression, Decision Tree, Random Forest and KNN.
- Meta-Learner: Logistic Regression.

**Stacking Regressor**
- Base Models: Decision Tree, Random Forest, Gradient Boosting and KNN.
- Meta-Learner: Linear Regression.

### 6. Model Evaluation and Comparison

Classification models were evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Regression models were evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

Visual comparisons were also created to understand the performance of different models.

## 📊 Model Performance

### Classification Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 61.73% | 0.4903 | 0.5205 | 0.5050 | 0.5979 |
| Bagging | 70.58% | 0.6193 | 0.5590 | 0.5876 | 0.7584 |
| AdaBoost | 72.79% | 0.6656 | 0.5513 | 0.6031 | 0.7853 |
| Gradient Boosting | 73.27% | 0.6667 | 0.5744 | 0.6171 | 0.7904 |
| LightGBM | 72.69% | 0.6489 | 0.5923 | 0.6193 | 0.7730 |
| XGBoost | 71.73% | 0.6404 | 0.5615 | 0.5984 | 0.7705 |
| Soft Voting | 69.04% | 0.6012 | 0.5179 | 0.5565 | 0.7440 |
| Stacking | **74.04%** | **0.6818** | **0.5769** | **0.6250** | **0.7924** |

### Regression Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Decision Tree | 11.1433 | 13.9421 | -0.0404 |
| Bagging | 7.9872 | 10.0118 | 0.4635 |
| AdaBoost | 8.7426 | 10.7272 | 0.3841 |
| Gradient Boosting | 7.9441 | 9.9023 | 0.4752 |
| LightGBM | 8.1237 | 10.0669 | 0.4576 |
| XGBoost | 8.0616 | 9.9996 | 0.4648 |
| Stacking | **7.8859** | **9.8447** | **0.4813** |

## 🏆 Final Model Selection

Based on the experimental results:

### Best Classification Model: Stacking Classifier

- Accuracy: 74.04%
- F1 Score: 0.6250
- ROC-AUC: 0.7924

The Stacking Classifier achieved the highest accuracy, F1 Score, and ROC-AUC among the evaluated classification models.

### Best Regression Model: Stacking Regressor

- MAE: 7.8859
- RMSE: 9.8447
- R² Score: 0.4813

The Stacking Regressor achieved the lowest prediction errors and the highest R² score among the evaluated regression models.

**Overall Finding:** Stacking was the best-performing ensemble technique for both classification and regression tasks in this experiment.

## 💡 Key Learnings

- Bagging improves model stability and reduces variance.
- Boosting improves predictive performance by learning from previous errors.
- Gradient Boosting performed strongly among the individual boosting algorithms.
- LightGBM achieved the highest recall among the evaluated boosting classifiers.
- Voting combines predictions from multiple models using majority voting or probability averaging.
- Stacking uses a meta-learner to combine predictions from different base models.
- Ensemble methods can outperform individual machine learning models.

## 🚀 Future Scope

- Perform more extensive hyperparameter tuning.
- Explore additional ensemble techniques.
- Improve classification recall to identify more students at risk of not completing courses.
- Improve regression performance through feature engineering.
- Validate models using cross-validation and additional unseen data.
- Develop a user-friendly application for making student outcome predictions.

## 📁 Project Structure

```text
Smart-Outcome-Predictor/
│
├── Smart_Outcome_Predictor.ipynb
├── README.md
│
└── data/
    └── Smart_Outcome_Predictor_Dataset.csv
```

*Note: The dataset should be placed in the `data` folder if you choose to include it in your local project structure. Update the CSV file path in the notebook accordingly.*

## ▶️ How to Run the Project

1. Clone this repository:

```bash
git clone <your-repository-link>
```

2. Navigate to the project directory:

```bash
cd Smart-Outcome-Predictor
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm xgboost jupyter
```

4. Place the dataset in the appropriate folder.

5. Open the Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Smart_Outcome_Predictor.ipynb` and run the cells.


Aspiring Data Analyst | Python | SQL | Excel | Power BI | Machine Learning
