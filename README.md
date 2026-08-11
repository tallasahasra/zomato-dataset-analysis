# zomato-dataset-analysis
Zomato restaurant data analysis using Python, Pandas, Matplotlib and Seaborn.
# Zomato Dataset Analysis

## Project Overview

This project analyzes the Zomato restaurant dataset to understand restaurant
ratings, cuisine preferences, location hotspots, pricing patterns, customer
votes and popular dishes.

The project was completed as part of a Data Science internship project.

## Objective

The main objectives of this project are:

- Analyze restaurant ratings.
- Identify restaurant location hotspots.
- Analyze popular cuisines.
- Study cuisine versus rating.
- Analyze price versus rating.
- Examine relationships between ratings, votes and cost.
- Identify popular dishes.
- Provide actionable business recommendations.

## Dataset

The cleaned dataset contains 41,665 restaurant records.

Important features include:

- Restaurant name
- Online ordering
- Table booking
- Rating
- Votes
- Location
- Restaurant type
- Popular dishes
- Cuisines
- Approximate cost for two people
- Price category

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the Zomato CSV dataset using Pandas.
2. Checked data types and missing values.
3. Removed duplicate records where required.
4. Cleaned text fields.
5. Converted ratings into numeric format.
6. Converted votes into numeric format.
7. Converted restaurant cost into numeric format.
8. Created price categories.
9. Split multiple cuisines for cuisine-level analysis.
10. Removed invalid ratings from rating-based calculations.

## Exploratory Data Analysis

The project analyzes:

- Rating distribution
- Restaurant location hotspots
- Popular cuisines
- Cuisine versus rating
- Price versus rating
- Correlation between rating, votes and cost
- Popular dishes

## Visualizations

The project includes:

1. Rating distribution
2. Location hotspots
3. Highest-rated locations
4. Popular cuisines
5. Highest-rated cuisines
6. Price versus rating
7. Correlation heatmap
8. Popular dishes WordCloud

## Key Findings

- Restaurant activity is concentrated in several Bangalore locations.
- North Indian is one of the most frequently represented cuisines.
- Chinese is also highly represented.
- Higher-priced restaurant categories have higher average ratings in this dataset.
- Rating has a positive relationship with votes.
- Popular dishes can be used for food-discovery and content recommendations.

## Business Recommendations

### 1. Location-Based Partnerships

Focus restaurant partnerships in high-density restaurant locations.

### 2. Cuisine-Based Content

Create food discovery pages based on popular and highly rated cuisines.

### 3. Value-Based Recommendations

Promote highly rated restaurants at affordable price points.

### 4. Popular Dish Content

Create content around trending and frequently liked dishes.

### 5. Data-Driven Restaurant Recommendations

Build a recommendation system using rating, votes, cuisine, location, price
and restaurant type.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- WordCloud
- Google Colab
- Jupyter Notebook
- Microsoft Word
- PDF

## Project Files

- `Zomato_Dataset_Analysis.ipynb` — Jupyter/Google Colab notebook
- `Zomato_Restaurant_Analysis_Report.pdf` — PDF report
- `Zomato_Restaurant_Analysis_Report.docx` — Word report
- `zomato_cleaned.csv` — cleaned dataset

## Conclusion

This project demonstrates an end-to-end data analysis workflow, including data
preprocessing, exploratory data analysis, visualization and business
recommendations.

The findings can help support restaurant partnerships, food discovery,
content strategy and future recommendation-system development.
