# Data Immersion & Wrangling — ApexPlanet Sales Dataset

**ApexPlanet Software Pvt Ltd — Data Analytics Internship, Task 1**

Acquiring, profiling, cleaning, and transforming a raw 1,000-row sales transactions dataset into an
analysis-ready dataset — with every data-quality issue found, decided on, and documented rather than
silently dropped.

## Objective

To rapidly get acquainted with a real-world-style dataset and practice the foundational first step of
any analysis: identifying data quality issues, cleaning them defensibly, and engineering features that
make the data ready for analysis or dashboarding.

## Dataset

`Sales_Dataset` — 1,000 rows x 12 columns of e-commerce-style sales transactions (order ID, date,
customer demographics, city, product, category, quantity, unit price, total sales).

## What's in this repo

```
.
├── data/
│   ├── raw/                       # Original, untouched dataset
│   │   └── ApexPlanet_DataAnalytics_Dataset.xlsx
│   └── cleaned/                   # Output of the cleaning script
│       └── cleaned_sales_dataset.csv
├── scripts/
│   └── data_cleaning.py           # Profiling + cleaning + feature engineering pipeline
├── reports/
│   └── data_quality_report.md     # Every issue found, with before/after numbers and rationale
├── data_dictionary.md             # Every column in the cleaned dataset: type, meaning, business use
├── linkedin_video_script.md       # Talking points + post caption for the task's video walkthrough
├── requirements.txt
└── README.md
```

## Data quality issues found

A full write-up with numbers and rationale is in [`reports/data_quality_report.md`](reports/data_quality_report.md).
Short version:

| Issue | Found | Resolution |
|---|---|---|
| Missing `Age` | 20 rows | Median-imputed + flagged (`Age_Was_Missing`) |
| Missing `City` | 13 rows | Filled with `"Unknown"` + flagged (`City_Was_Missing`) |
| Non-unique `Order_ID` | 9 rows share one ID | Flagged + given a safe surrogate key (`Row_UID`) |
| `Order_Date` stored as text | 1,000 rows | Converted to real `datetime`, standardized output format |
| `Customer_ID` linked to multiple `Customer_Name`s | 105 rows | Flagged (`Customer_Identity_Flag`) for manual review |
| `Customer_Name` unreliable as an identity key | 425 unique names for 947 unique IDs | Documented — use `Customer_ID` instead |
| Statistical outliers in `Total_Sales` | 19 rows | Flagged, not deleted (genuine high-value orders) |

## Feature engineering

From the cleaned data, the script derives: `Order_Year`, `Order_Month`, `Order_Month_Name`,
`Order_Quarter`, `Order_Weekday`, `Is_Weekend`, `Age_Group` (5 bands), `Customer_Order_Count`, and
`High_Value_Order` — see [`data_dictionary.md`](data_dictionary.md) for the full reference.

## How to run it

```bash
git clone <this-repo-url>
cd ApexPlanet_Task1_Data_Wrangling
pip install -r requirements.txt
python scripts/data_cleaning.py
```

This reads `data/raw/ApexPlanet_DataAnalytics_Dataset.xlsx`, prints a full before/after data-quality
profile to the console, and writes the cleaned dataset to `data/cleaned/cleaned_sales_dataset.csv`.

## Tools used
Python, pandas, NumPy, openpyxl

## Author
*(add your name here)* — Data Analytics Intern, ApexPlanet Software Pvt Ltd
