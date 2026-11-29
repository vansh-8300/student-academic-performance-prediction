# Student Academic Performance Prediction

A beginner-friendly machine-learning classification project that predicts whether a student is likely to **PASS** or **FAIL** using study hours, attendance, previous marks, and assignment completion.

## Project Overview

- **Type:** Machine Learning Classification
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Google Colab/Jupyter
- **Dataset:** 500 synthetic student records stored in a CSV file
- **Target:** `PASS` / `FAIL`

> **Dataset disclaimer:** The data is synthetic and the target labels are created using a designed rule with noise. Metrics are for educational demonstration only and are not validated for real student assessment.

## Files

- `Student_Academic_Performance_Prediction_Project.ipynb` - notebook containing CSV loading, exploratory data analysis, model training, evaluation, comparison, and sample prediction.
- `student_academic_performance_dataset.csv` - the dataset used by the notebook.
- `Student_Academic_Performance_Prediction_Presentation.pptx` - project presentation.

## Features

- Study hours
- Attendance percentage
- Previous marks
- Assignment completion percentage

## Machine Learning Models

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier

## How to Run

1. Open the notebook in Google Colab.
2. Run the cells from top to bottom.
3. The notebook first loads the CSV from this public GitHub repository using `pandas.read_csv()`.
4. If the GitHub download is unavailable, a Google Colab upload prompt appears. Upload `student_academic_performance_dataset.csv`.
5. Review the charts, metrics, model comparison, and example prediction.

## Workflow

CSV loading → Data inspection → Data cleaning → Exploratory Data Analysis → Feature/target setup → Train/test split → Model training → Evaluation/comparison → Example prediction

## Limitations and Future Scope

This is a learning prototype using synthetic data. Future improvements could include validated real-world data with appropriate privacy safeguards, additional features, improved validation, and a user interface for entering student indicators.
