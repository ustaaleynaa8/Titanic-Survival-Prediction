# Titanic Survival Prediction using Machine Learning

## 📌 Project Overview

This project was developed as the final assignment for a Machine Learning course. The objective is to predict whether a passenger survived the Titanic disaster by applying a complete end-to-end machine learning workflow.

The project includes data exploration, data preprocessing, feature engineering, feature selection, model training, model comparison, hyperparameter optimization, and final model evaluation.

---

## 📂 Dataset

- **Dataset:** Titanic Dataset
- **Source:** Kaggle Titanic Dataset
- **Dataset Link:** https://www.kaggle.com/competitions/titanic/data
- **Problem Type:** Binary Classification
- **Target Variable:** `Survived`

### Features

The dataset contains passenger information such as:

- Passenger Class (Pclass)
- Sex
- Age
- Number of Siblings/Spouses (SibSp)
- Number of Parents/Children (Parch)
- Fare
- Port of Embarkation (Embarked)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## 🚀 Machine Learning Workflow

The following steps were applied during the project:

1. Dataset Loading
2. Data Exploration
3. Missing Value Analysis
4. Categorical Feature Encoding
5. Outlier Analysis
6. Feature Engineering
7. Feature Selection
8. Train / Validation / Test Split
9. Feature Scaling
10. Model Training
11. Model Comparison
12. Hyperparameter Optimization using GridSearchCV
13. Final Model Evaluation
14. Model Interpretation

---

## 🤖 Models Used

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest

---

## 📊 Best Model

According to the validation results, the **K-Nearest Neighbors (KNN)** model achieved the highest performance.

The model was optimized using **GridSearchCV**, and the optimized model achieved approximately **79% Accuracy** on the test dataset.

---

## 📈 Evaluation Metrics

The following evaluation metrics were used:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## 📁 Project Structure

```text
Titanic-Survival-Prediction
│
├── data
│   └── train.csv
│
├── notebooks
│   └── titanic_survival_prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/ustaaleynaa8/Titanic-Survival-Prediction.git
```

Navigate to the project directory:

```bash
cd Titanic-Survival-Prediction
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/titanic_survival_prediction.ipynb
```

---

## 📌 Results

Three different machine learning models were trained and compared using validation data.

Among the evaluated models, **K-Nearest Neighbors (KNN)** achieved the highest validation performance. After hyperparameter optimization using **GridSearchCV**, the optimized model achieved approximately **79% test accuracy**.

The results indicate that passenger characteristics such as **gender**, **passenger class**, and **fare** have a stronger relationship with survival.

---

## 📌 Conclusion

This project demonstrates a complete end-to-end machine learning pipeline, including data preprocessing, feature engineering, model training, hyperparameter optimization, and evaluation.

The optimized KNN model produced satisfactory classification performance and successfully fulfilled the objectives of the project.

---

## 👩‍💻 Author

**Aleyna Usta**

GitHub: https://github.com/ustaaleynaa8
