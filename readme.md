# Indonesia Skincare Product Data Analysis

## 📋 Project Overview

This project analyzes skincare product trends in Indonesia for **Sociolla**, a beauty retail e-commerce platform. The goal is to optimize Sociolla's growth and revenue by deriving data-driven insights from product data scraped from their website.

The analysis focuses on understanding customer preferences, product performance, and market trends to support strategic business decisions.

**Objective:** Increase Sociolla revenue by 10% through optimizing skincare trends and customer preferences.

- **Tableau Link:** [Sociolla Data Visualization](https://public.tableau.com/app/profile/tarahatty.r/viz/Sociolla_17730477296150/Dashboard1?publish=yes)

---

## 🎯 Business Understanding

### Background
The beauty industry in Indonesia has shown significant growth, especially since the COVID-19 pandemic, with increased awareness of self-care among Indonesian women. Sociolla, as a pioneer in beauty retail e-commerce, has experienced growth in market share and revenue, making data-driven insights crucial for maintaining competitive advantage.

### Problem Statement
- **Specific:** Analyze product trends and customer preferences in the beauty market
- **Measurable:** Increase InBeauty revenue by 10% through the skincare section
- **Achievable:** Gather data and insights from the e-commerce website
- **Relevant:** Optimize gross merchandise value and develop in-house skincare brands
- **Time-bound:** Achieve targets within a one-year period

### Key Exploration Questions
1. What are the favorite brands according to ratings?
2. Which products have the highest engagement?
3. Which product features/categories are associated with higher repurchase?
4. Which products and brands have the highest retention sales?
5. What are the central tendency and dispersion of the data?
6. Is the price of the treatment category significantly higher than other categories?

---

## 📊 Data Source

- **Dataset:** Skincare product data scraped from sociolla.com
- **Data Size:** 3,005 rows × 15 columns

### Dataset Columns
| Column | Description |
|--------|-------------|
| brand | Product brand name |
| product | Product name |
| main_category | Product main category |
| category_1, category_2, category_3 | Hierarchical product categories |
| avg_rating | Average product rating |
| wishlist | Number of wishlist additions |
| reviews | Total reviews count |
| recommended | Number of recommendations |
| repurchase_yes | Number of repurchase "yes" responses |
| repurchase_maybe | Number of repurchase "maybe" responses |
| repurchase_no | Number of repurchase "no" responses |
| median_price | Product median price |

---

## 🛠️ Tools & Libraries

- **Python 3**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical operations
- **Matplotlib & Seaborn** - Data visualization
- **SciPy** - Statistical analysis (Shapiro-Wilk, Mann-Whitney U Test)

---

## 📈 Methodology & Analysis

### 1. Data Loading & Cleaning
- Imported dataset and performed initial exploration
- Removed white spaces from column names and categorical values
- Checked for missing values (none found)
- Checked for duplicates (none found)
- Removed the `Retention_Sales` column due to incorrect assumptions

### 2. Exploratory Data Analysis

#### Favorite Brands by Rating
- **Cosrx** (322.35)
- **Avoskin** (268.64)
- **Ponds** (227.69)
- **Safi** (217.86)
- **Wardah** (201.15)

#### Top Engagement Products (by Reviews)
1. Micellar Water (21,536 reviews)
2. AHA/BHA Clarifying Treatment Toner (18,617 reviews)
3. Low pH Good Morning Cleanser (18,482 reviews)
4. Gentle Skin Cleanser (15,833 reviews)
5. Sun Battle SPF 30 PA+++ (13,507 reviews)

#### Top Product Categories by Engagement
- **Treatment** (302,626 reviews)
- **Cleanser** (226,178 reviews)
- **Moisturizer** (135,125 reviews)
- **Face Mask** (135,078 reviews)
- **Sunscreen** (99,578 reviews)

#### Repurchase Analysis
Top categories for repurchase:
1. Treatment (215,661)
2. Cleanser (166,313)
3. Face Mask (102,460)
4. Moisturizer (92,928)
5. Sunscreen (72,869)

Top sub-categories for repurchase:
1. Toner (82,356)
2. Sheet Mask (79,985)
3. Face Wash (74,176)
4. Sunscreen (72,861)
5. Face Cream & Lotion (65,352)

#### Top Products by Repurchase
1. Micellar Water (17,653)
2. Low pH Good Morning Cleanser (14,977)
3. AHA/BHA Clarifying Treatment Toner (12,658)
4. Gentle Skin Cleanser (10,667)
5. Vitamin Micellar Water Brightening Rose (9,542)

#### Top Brands by Repurchase
1. **Cosrx** (82,098)
2. **Garnier** (52,356)
3. **Avoskin** (33,800)
4. **Emina** (29,001)
5. **Npure** (27,346)

#### Wishlist Analysis
Top products with highest wishlist counts indicate high purchase potential:
1. Low pH Good Morning Cleanser (58,568)
2. AHA/BHA Clarifying Treatment Toner (53,718)
3. Essence Toner (49,141)
4. Advanced Snail Mucin 96 Power Essence (41,465)
5. Miraculous Refining Toner (34,969)

### 3. Descriptive Statistics
- **Avg Rating:** Mean = 3.93, Median = 4.61, Skewness = -1.86 (negative skew)
- **Price:** Mean = Rp218,640, Median = Rp149,000, Skewness = 3.97 (positive skew)
- All numerical columns are not normally distributed

### 4. Hypothesis Testing
**Question:** Is the treatment category significantly more expensive than other categories?

- **H₀:** Average price of treatment category is NOT more expensive
- **H₁:** Average price of treatment category IS more expensive

**Result:**
- Test: Mann-Whitney U Test (data not normally distributed)
- p-value < 0.05
- **Reject H₀** - Treatment category is significantly more expensive

---

## 💡 Key Conclusions

1. **Top Brands:** Cosrx (Korean) and Avoskin/Wardah (local) are the most preferred brands by customers based on rating and repurchase counts.

2. **Price & Value:** Although the treatment category is significantly more expensive, it has the highest repurchase count, indicating that women are willing to invest more in self-care beyond basic routines.

3. **Product Strategy:** If Sociolla plans to develop an in-house brand, they should prioritize launching **cleanser and treatment products**, as these have the highest repurchase rates.

4. **Customer Engagement:** Products from **Cosrx** (particularly Low pH Cleanser and AHA/BHA Toner) show the highest customer trust and repurchase rates.

5. **Market Opportunity:** The treatment category represents the most promising segment for revenue growth and product development.

---

## 🔧 Requirements
