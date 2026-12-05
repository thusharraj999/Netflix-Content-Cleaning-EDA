# Netflix Content Cleaning and Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on cleaning and analyzing Netflix's Movies and TV Shows dataset using Python. The goal is to explore Netflix's content catalogue, identify patterns, and extract meaningful business insights through data analysis and visualization.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Power BI 
- VS Code

## Dataset

- **Source:** [Netflix Movies and TV Shows Dataset – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Original Records:** 8,807
- **Original Columns:** 12

## Project Workflow

1. Data Loading – Imported the dataset using Pandas.
2. Data Exploration – Examined dataset structure, data types, and statistical summaries.
3. Data Cleaning – Handled missing values, checked duplicates, and cleaned date columns.
4. Feature Engineering – Extracted year and month from the date Netflix added each title.
5. Exploratory Data Analysis – Analyzed content types, countries, ratings, and yearly additions.
6. Data Visualization – Created charts using Matplotlib.
7. Business Insights – Identified important patterns in Netflix's content catalogue.

## Data Cleaning Summary

- Preserved all 8,807 records.
- Filled missing director, cast, country, rating, and duration values with "Unknown".
- Converted date_added into datetime format.
- Created year_added and month_added columns.
- Verified that no duplicate rows remained.
- Preserved the 10 genuinely missing date values.

## Visualizations

### 1. Top 10 Countries by Netflix Content

![Top Countries](visualizations/top_10_countries.png)

### 2. Netflix Content by Rating

![Content Ratings](visualizations/content_ratings.png)

### 3. Movies vs TV Shows Distribution

![Content Distribution](visualizations/content_distribution.png)

### 4. Netflix Content Added Over Time

![Yearly Content Trends](visualizations/yearly_content_trends.png)

## Key Business Insights

- Movies represent approximately 69.6% of Netflix content.
- TV Shows represent approximately 30.4%.
- The United States contributes the highest number of titles (3,689).
- India is the second-largest contributor with 1,046 titles.
- TV-MA is the most common content rating (3,207 titles).
- 2018 is the most frequent original release year.
- The dataset contains Netflix content additions through September 2021.

## Power BI Dashboard

An interactive Netflix Content Analysis dashboard was developed using Microsoft Power BI to explore content distribution, ratings, countries, genres, and yearly content additions.

### Dashboard Preview

![Netflix Power BI Dashboard](./visualizations/netflix_dashboard.png)

### Dashboard Features

- KPI cards for total titles, movies, TV shows, and content percentages.
- Yearly Netflix content addition trends.
- Movies vs TV Shows distribution.
- Top 10 countries by content count.
- Top 10 genres.
- Content ratings analysis.
- Original release year analysis.
- Interactive filters for Movies and TV Shows.

### Tools Used

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)

## Conclusion

This project demonstrates practical skills in data cleaning, exploratory data analysis, data visualization, and extracting meaningful business insights using Python.

It helped develop hands-on experience working with a real-world dataset and transforming raw data into useful analytical findings.

## Author

**Thushar Raj**

Aspiring Data Analyst

[GitHub Profile](https://github.com/thusharraj999)
