# Mallcustomers_data_imputation
# Data Analysis and Missing Value Imputation Using Python

## 1. Project Overview

This project focuses on analysing and comparing an original dataset with a noisy dataset containing missing values. It demonstrates basic statistical analysis, data visualization, and missing value imputation techniques using Python.

The main objective is to understand how missing values affect statistical measures such as mean and median and how different imputation techniques can be used to handle missing data.

## 2. Objectives

- Load and analyse original and noisy datasets.
- Calculate statistical measures such as Mean and Median.
- Compare the statistical characteristics of both datasets.
- Visualize data distributions using different plots.
- Identify the impact of missing values on numerical data.
- Handle missing values using Mean and Median imputation techniques.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Coding environment |

## 4. Dataset Description

Two datasets are used in this project:

**Original Dataset:**
- The original dataset downloaded from Kaggle or another data source.
- Contains the original numerical values without manually introduced missing values.

**Noisy Dataset:**
- A modified version of the original dataset.
- Some numerical values are manually deleted and replaced with missing values (NaN).
- Used to study the effect of missing data on statistical analysis.

## 5. Project Workflow

The project follows these major steps:

1. **Dataset Loading:** Upload and load the original and noisy CSV datasets using Pandas.

2. **Statistical Analysis:** Calculate the mean and median for numerical columns in both datasets.

3. **Data Visualization:** Generate histograms and boxplots to understand and compare data distributions.

4. **Missing Value Handling:** Apply mean and median imputation to replace missing values.

5. **Comparison:** Compare statistical measures before and after imputation to understand the changes in the dataset.

## 6. Visualizations

The following visualizations are generated:

- **Histogram:** Displays the frequency distribution of numerical values.
- **Boxplot:** Helps understand the spread of data and identify potential outliers.

These plots help visualize the differences between the original and noisy datasets.

## 7. Missing Value Imputation Techniques

Two imputation techniques are implemented:

**Mean Imputation:**

Missing values are replaced with the average of the available numerical values.

**Median Imputation:**

Missing values are replaced with the middle value of the available numerical observations.

Both techniques are applied separately to the datasets to compare their effects on statistical measures.

## 8. How to Run the Project

1. Clone or download this repository.
2. Open Google Colab.
3. Upload the `bdexercise.ipynb` notebook.
4. Run the notebook cells in sequence.
5. Upload the original dataset when prompted.
6. Upload the noisy dataset when prompted.
7. Execute the remaining cells to view statistical results, visualizations, and imputation comparisons.



## 9. Expected Outcomes

- Understanding the difference between original and noisy datasets.
- Observing how missing values influence mean and median.
- Understanding data distributions through visualizations.
- Learning how mean and median imputation work.
- Comparing statistical measures before and after missing value treatment.

## 10. Conclusion

This project provides practical experience in data preprocessing and exploratory data analysis. It demonstrates how missing values can affect statistical analysis and how mean and median imputation techniques can be used to handle incomplete numerical data.

The project also highlights the importance of data cleaning and preprocessing before performing further statistical analysis or building predictive models.

---


