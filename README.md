# End-to-End Sales Data Analysis

An end-to-end exploratory data analysis (EDA) mini-project on Indian retail sales data using Python, `pandas`, and `matplotlib`. The notebook covers data loading, cleaning (missing values and duplicate removal), KPI reporting, monthly and regional revenue analysis, and visualizations.

## Project Structure

```text
End to End Sales Data Analysis Mini Project/
├── End-to-End Sales Data Analysis .ipynb   # Main analysis & visualization notebook
├── Indian_Retail_Sales.csv                 # Raw dataset (601 rows, 13 columns)
├── Indian_Retail_Sales_cleaned.csv         # Cleaned dataset (582 rows, 13 columns)
├── README.md
└── LICENSE
```

## Dataset Overview

- **Period:** January 2025 – December 2025 (`2025-01-01` to `2025-12-31`)
- **Raw Records:** 601 rows | **Cleaned Records:** 582 rows
- **Entities:** 147 unique customers, 12 unique products, 4 regions (`R01`–`R04`)
- **Columns:** `Order_ID`, `Order_Date`, `Customer_ID`, `Product_ID`, `Region_ID`, `Quantity`, `Unit_Price_INR`, `Discount_Rate`, `Payment_Method`, `Sales_Channel`, `Order_Status`, `Gross_Amount_INR`, `Net_Amount_INR`

## Workflow & Analysis Steps

1. **Data Loading:** Loaded `Indian_Retail_Sales.csv` (601 × 13) into a `pandas` DataFrame.
2. **Data Cleaning:**
   - Removed rows with missing values (`dropna()` -> 583 rows).
   - Identified and removed 1 duplicate row (`ORD00036` -> 582 rows).
   - Exported the cleaned dataset to `Indian_Retail_Sales_cleaned.csv`.
3. **KPI & Sales Summary:** Computed gross sales, net sales, average order value, customer spend metrics, and order status distribution.
4. **Trend & Regional Breakdown:** Aggregated monthly net sales and regional performance (`R01`–`R04`).
5. **Visualizations (`matplotlib`):**
   - Monthly Net Sales bar chart
   - Net Sales by Region bar chart
   - Net Sales by Order Status bar chart

## Key Findings

| Metric                               | Value                                                         |
| :----------------------------------- | :------------------------------------------------------------ |
| **Total Clean Orders**         | 582                                                           |
| **Total Gross Sales**          | ₹24,594,750.00                                               |
| **Total Net Sales**            | ₹22,767,316.72                                               |
| **Average Net Order Value**    | ₹39,119.10                                                   |
| **Average Monthly Net Sales**  | ₹1,897,276.39                                                |
| **Total Unique Customers**     | 147                                                           |
| **Average Spend per Customer** | ₹154,879.71                                                  |
| **Delivery Rate**              | 80.07% (466 Delivered, 46 Returned, 42 Pending, 28 Cancelled) |
| **Top Performing Region**      | `R01` (₹9,869,308.60)                                      |
| **Peak Sales Month**           | `2025-08` (₹3,168,229.75)                                  |

## Getting Started

### Prerequisites

- Python 3.8+
- `pandas`
- `matplotlib`
- Jupyter Notebook / JupyterLab (or VS Code with the Jupyter extension)

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd "<your-repo-name>"
   ```
2. Install dependencies:
   ```bash
   pip install pandas matplotlib jupyter
   ```
3. Open `End-to-End Sales Data Analysis .ipynb` and run all cells.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
