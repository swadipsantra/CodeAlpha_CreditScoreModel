# CodeAlpha_CreditScoreModel

# 💳 Credit Scoring Model (CodeAlpha Internship - Task 1)

## 📌 Project Overview

This project aims to predict an individual's **creditworthiness** using machine learning classification algorithms. The model analyzes financial and personal attributes to determine whether a person is a **good** or **bad** credit risk.

---

## 🎯 Objective

To build a classification model that predicts credit risk using historical financial data.

---

## 🧠 Algorithms Used

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

---

## 📂 Dataset

* Dataset used: **German Credit Data**
* Contains customer details such as:

  * Age
  * Job
  * Housing
  * Saving accounts
  * Checking accounts
  * Credit amount
  * Duration
  * Purpose
* Target variable:

  * `Risk` → (Good = 1, Bad = 0)

---

## ⚙️ Project Workflow

### 1. Data Preprocessing

* Handled missing values using **SimpleImputer**
* Encoded categorical variables using **LabelEncoder**
* Feature scaling using **StandardScaler**

### 2. Train-Test Split

* 80% training data
* 20% testing data

### 3. Model Training

* Trained 3 models:

  * Logistic Regression
  * Decision Tree
  * Random Forest

### 4. Model Evaluation

* Accuracy Score
* Classification Report:

  * Precision
  * Recall
  * F1-Score

---

## 📊 Confusion Matrix

The confusion matrix helps evaluate model performance by comparing actual vs predicted values.

* True Positives (TP)
* True Negatives (TN)
* False Positives (FP)
* False Negatives (FN)

Visualization is done using **Seaborn Heatmap**.

---

## 📈 ROC Curve & AUC Score

* ROC (Receiver Operating Characteristic) curve shows model performance.

* AUC (Area Under Curve) indicates how well the model distinguishes classes.

* AUC closer to **1.0** → Better model

* AUC closer to **0.5** → Poor model

---

## 📉 Sample Output

### Accuracy Comparison

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | ~XX%     |
| Decision Tree       | ~XX%     |
| Random Forest       | ~XX%     |


---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## ▶️ How to Run

```bash
# Clone repository
git clone https://github.com/your-username/CodeAlpha_CreditScoring

# Navigate to folder
cd CodeAlpha_CreditScoring

# Install dependencies
pip install -r requirements.txt

# Run the notebook/script
python main.py
```

---

## 📌 Results

* Random Forest generally performs best among the models.
* ROC-AUC score confirms strong classification capability.
* Confusion matrix shows balanced prediction performance.

---

## 🚀 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Feature engineering
* Use advanced models like XGBoost
* Deploy using Streamlit or Flask

---

## 👨‍💻 Author

**Your Name**
CodeAlpha Machine Learning Intern Swadip Santra

---

## 🔗 Submission Requirements Completed

✔ LinkedIn Post
✔ GitHub Repository
✔ Model Implementation
✔ Evaluation Metrics (Precision, Recall, F1, ROC-AUC)

---

## 📜 License

This project is for educational purposes under CodeAlpha Internship.
\]
