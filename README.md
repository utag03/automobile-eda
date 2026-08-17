# Automobile Price Analysis — Exploratory Data Analysis

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on an automobile dataset to understand the factors associated with vehicle prices.

The analysis uses Python to explore vehicle specifications, categorical characteristics, fuel efficiency, and their relationships with price.

## 🎯 Objectives

* Understand the structure and characteristics of the automobile dataset
* Analyze numerical and categorical variables
* Explore relationships between vehicle specifications and price
* Compare average prices across vehicle categories
* Identify variables with strong relationships with price
* Communicate findings using data visualizations

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Requests
* Jupyter Notebook

## 📊 Dataset

The dataset contains **201 automobile records and 29 variables** covering vehicle characteristics such as:

* Make
* Body style
* Drive wheels
* Engine size
* Horsepower
* Curb weight
* City MPG
* Highway MPG
* Price
* Fuel type

The notebook downloads the dataset programmatically when it is executed.

## 🔍 Analysis Performed

### Data Understanding

* Dataset dimensions
* Data types
* Numerical descriptive statistics
* Categorical variable analysis

### Exploratory Analysis

* Distribution analysis
* Categorical frequency analysis
* Scatter plots
* Correlation analysis
* GroupBy analysis
* Pivot tables
* Heatmap visualization

### Key Findings

* Engine size has a strong positive relationship with vehicle price, with a correlation of approximately **0.87**.
* Rear-wheel-drive vehicles have the highest average price among the drive-wheel categories in this dataset.
* Body style is associated with differences in average vehicle price.
* Engine location is highly imbalanced, with almost all observations representing front-engine vehicles, limiting its usefulness for comparison.
* Vehicle specifications such as engine size, horsepower, dimensions, and fuel economy provide useful variables for understanding price differences.

## 📁 Project Structure

```text
automobile-eda/
│
├── README.md
├── automobile_eda.ipynb
├── requirements.txt
│
├── data/
│   └── README.md
│
└── images/
    └── key_visualizations/
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd automobile-eda
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
automobile_eda.ipynb
``'


and run the cells from top to bottom.

## 📈 Future Improvements

* Build a machine learning model to predict automobile prices
* Perform feature selection
* Compare regression algorithms
* Evaluate model performance using appropriate metrics
* Create an interactive dashboard using Power BI, Tableau, or Streamlit

## 👤 Author

**Utkarsh Agrawal**
