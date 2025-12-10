# netflix-data-analysis
Netflix Movies and TV Shows Data Analysis Project

This project analyzes the Netflix dataset to uncover insights about content distribution, growth over the years, genres, ratings, and country-wise contributions.  
It is a part of my Machine Learning & Data Analysis learning roadmap.

---

## 📁 Dataset

**Dataset Name:** Netflix Movies and TV Shows  
**Source:** Kaggle  
Link: https://www.kaggle.com/datasets/shivamb/netflix-shows

---

## 🧠 Objective

The goal of this project is to perform exploratory data analysis (EDA) using Python to understand:

- How many Movies vs TV Shows are on Netflix  
- How Netflix's content library has grown over the years  
- Top countries producing content  
- Most frequent genres  
- Rating distribution  
- Overall insights from the dataset  

---

## 🛠️ Technologies Used

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

---

## 📊 Visualizations & Insights

### ✔️ 1. Movies vs TV Shows
A count plot showing that Netflix has more **Movies** compared to **TV Shows**.

### ✔️ 2. Content Added Over the Years
A year-wise trend showing Netflix added the most titles between **2018–2020**, indicating rapid global expansion.

### ✔️ 3. Top 10 Countries with Most Content
The **United States** leads by a large margin, followed by **India**, **UK**, and **Japan**.

### ✔️ 4. Top Genres on Netflix
Most common genres include:
- Dramas  
- International Movies  
- Documentaries  

### ✔️ 5. Rating Distribution
Ratings like **TV-MA** and **TV-14** dominate, showing that Netflix's audience is mainly teens and adults.

---

## 🧼 Data Cleaning

Missing values were replaced with:
- Director → `"Unknown"`
- Cast → `"Not Available"`
- Country → `"Unknown"`
- Rating → `"Not Rated"`
- Date Added → Converted safely with `errors='coerce'`

---

## 📘 Summary

Netflix’s content library:
- Contains more **Movies** than **TV Shows**  
- Grew significantly after **2016**  
- Is primarily produced by the **USA** and **India**  
- Focuses heavily on **drama** and **international** content  
- Caters mostly to a **mature audience**  

---

## 🚀 How to Run

1. Download the notebook:  
   `Netflix_Data_Analysis.ipynb`

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
