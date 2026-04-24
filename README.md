# 👨🏻‍💻 Customer Shopping Behavior Data Analysis

## Complete End-to-End Data Analytics Portfolio Project

This project represents a complete, industry-standard, end-to-end data analytics workflow, designed to mirror the real responsibilities of professional analysts in modern business environments. The project encompasses all critical stages of data analysis, from data preparation and modeling to insight generation, visualization, and reporting.

## 📌 Project Overview

**Objective:** Simulate a corporate-grade end-to-end data analytics workflow, demonstrating the ability to translate raw customer data into strategic business intelligence.

### Core Components:

**✅ Data Preparation & Exploratory Data Analysis (Python)**

- Import and explore the raw customer shopping dataset
- Perform data cleaning and transformation
- Handle missing values and data inconsistencies
- Prepare data for database loading

**✅ Data Analysis (SQL)**

- Extract and analyze customer purchasing patterns
- Segment customers based on behavior and demographics
- Calculate key business metrics (revenue, retention, loyalty)
- Answer critical business questions with SQL queries
- Sample analyses include:
  - Revenue comparison by gender
  - Discount effectiveness analysis
  - Product performance rankings
  - Shipping type impact on purchase amounts
  - Subscription vs. non-subscription spending patterns
  - Customer segmentation (New, Returning, Loyal)
  - Age group revenue contribution

**✅ Visualization & Business Intelligence (Power BI)**

- Connect SQL database to Power BI
- Build interactive dashboards for stakeholder insights
- Create visual representations of key patterns and trends
- Enable data-driven decision making

**✅ Reporting & Presentation**

- Comprehensive project documentation
- Executive summary of findings
- Clear business recommendations
- Professional presentation materials

## 📊 Dataset Overview

The project uses a customer shopping behavior dataset with **18 key attributes**:

| Attribute              | Description                  | Type        |
| ---------------------- | ---------------------------- | ----------- |
| Customer ID            | Unique customer identifier   | Numeric     |
| Age                    | Customer age                 | Numeric     |
| Gender                 | Customer gender              | Categorical |
| Item Purchased         | Product name                 | Categorical |
| Category               | Product category             | Categorical |
| Purchase Amount        | Transaction amount in USD    | Numeric     |
| Location               | Customer location (US state) | Categorical |
| Size                   | Product size                 | Categorical |
| Color                  | Product color                | Categorical |
| Season                 | Purchase season              | Categorical |
| Review Rating          | Customer review rating (1-5) | Numeric     |
| Subscription Status    | Active subscription status   | Categorical |
| Shipping Type          | Shipping method              | Categorical |
| Discount Applied       | Whether discount was used    | Categorical |
| Promo Code Used        | Whether promo code was used  | Categorical |
| Previous Purchases     | Number of prior purchases    | Numeric     |
| Payment Method         | Payment type used            | Categorical |
| Frequency of Purchases | Purchase frequency pattern   | Categorical |

### Product Categories:

- Clothing
- Footwear
- Accessories
- Outerwear

### Key Insights Generated:

- Customer revenue segmentation by demographics
- Loyalty and retention patterns
- Discount effectiveness and impact
- Shipping type preferences and performance
- Subscription value analysis
- Product popularity rankings
- Age-based revenue distribution

## 🛠️ Getting Started

### Prerequisites:

- Python 3.8+
- Jupyter Notebook
- SQL Database (MySQL, PostgreSQL, or MS SQL Server)
- Power BI Desktop
- Basic knowledge of Python, SQL, and data analysis concepts

### Installation & Setup:

#### Step 1: Clone or Download the Repository

```bash
git clone https://github.com/tanbiralam/Customer-Shopping-Behavior-Data-Analysis.git
cd Customer-Shopping-Behavior-Data-Analysis
```

#### Step 2: Set Up Python Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install required packages
pip install pandas numpy matplotlib seaborn jupyter sqlalchemy
```

#### Step 3: Exploratory Data Analysis with Python

1. Open `Customer_Shopping_Behavior_Analysis.ipynb` in Jupyter Notebook
2. Execute the notebook to:
   - Import the CSV dataset
   - Explore data structure and statistics
   - Perform data cleaning and transformation
   - Prepare data for database loading
   - Visualize initial patterns and distributions

```bash
jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb
```

#### Step 4: Set Up SQL Database

1. Create a new database in your SQL system
2. Use Python notebook to connect to the database
3. Load the cleaned data into SQL tables
4. Verify data integrity and table structure

#### Step 5: Run SQL Analytical Queries

1. Open `customer_behavior_sql_queries.sql`
2. Execute queries to answer key business questions:
   - Revenue analysis by customer demographics
   - Product performance and ratings
   - Customer segmentation and loyalty
   - Discount and promotion effectiveness
   - Shipping preferences impact
   - And more...

#### Step 6: Visualize in Power BI (Optional)

1. Open `customer_behavior_dashboard.pbix` in Power BI Desktop
2. Connect to your SQL database
3. Explore interactive dashboards showing:
   - Customer segments and their value
   - Revenue trends and patterns
   - Product performance metrics
   - Shipping and discount analysis
   - Subscription impact analysis

#### Step 7: Document Findings

- Review `Business Problem Document.pdf` for context
- Check `Customer Shopping Behavior Analysis.pdf` for detailed analysis
- Examine `Customer-Shopping-Behavior-Analysis.pptx` for presentation insights

## 📋 SQL Queries Included

The project includes 10 comprehensive SQL queries answering critical business questions:

1. **Revenue by Gender**: Compare total revenue generated by male vs. female customers
2. **High-Spending Discount Users**: Identify discount users exceeding average spend
3. **Top Rated Products**: Find the 5 highest-rated products by customer reviews
4. **Shipping Type Performance**: Compare average purchase amounts by shipping method
5. **Subscription Impact**: Analyze spending patterns between subscribers and non-subscribers
6. **Discount Distribution**: Identify products with highest discount application rates
7. **Customer Segmentation**: Classify customers as New, Returning, or Loyal
8. **Category Leaders**: Find top 3 most-purchased products in each category
9. **Repeat Buyer Analysis**: Correlation between repeat purchases and subscription status
10. **Age Group Revenue**: Calculate revenue contribution by age group

## 🎯 Key Learning Outcomes

By completing this project, you'll master:

✅ **Data Cleaning & Preparation**: Handle real-world data quality issues
✅ **Python Data Analysis**: Use Pandas, NumPy for data manipulation
✅ **SQL Proficiency**: Write complex queries, use JOINs, window functions, CTEs
✅ **Business Intelligence**: Extract actionable insights from raw data
✅ **Dashboard Creation**: Design and build interactive Power BI dashboards
✅ **Data Visualization**: Communicate insights effectively with charts and graphs
✅ **Business Thinking**: Understand how data drives business decisions
✅ **Portfolio Development**: Create impressive work samples for job applications

## 📁 Project Structure

```
customer-trends-data-analysis-SQL-Python-PowerBI/
├── README.md                                    # This file
├── LICENSE                                      # MIT License
├── customer_shopping_behavior.csv               # Raw dataset (~500 records)
├── Customer_Shopping_Behavior_Analysis.ipynb    # Python analysis notebook
├── customer_behavior_sql_queries.sql            # 10 analytical SQL queries
├── customer_behavior_dashboard.pbix             # Power BI interactive dashboard
├── Business Problem Document.pdf                # Project context and questions
├── Customer Shopping Behavior Analysis.pdf      # Detailed analysis findings
└── Customer-Shopping-Behavior-Analysis.pptx     # Executive presentation
```

## 💡 Business Questions Answered

This project systematically answers:

- How do customer demographics influence purchasing behavior?
- What products perform best across different seasons?
- How effective are discounts and promotions?
- What is the value of customer loyalty programs?
- Which shipping methods drive customer satisfaction?
- How do age groups differ in spending patterns?
- What are the characteristics of high-value customers?
- How to segment customers for targeted marketing?

## 🔧 Technical Stack Details

### Python Libraries

- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Static visualization
- **Seaborn**: Statistical data visualization
- **SQLAlchemy**: SQL toolkit and ORM
- **Jupyter**: Interactive notebook environment

### Database Support

- MySQL 5.7+
- PostgreSQL 10+
- Microsoft SQL Server 2016+

### Power BI Features

- Data model relationships
- DAX calculations
- Interactive filters and slicers
- KPI cards and trend analysis
- Drill-down capabilities

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!

To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes with clear commit messages
4. Submit a pull request with a detailed description

## 🐛 Troubleshooting

**Database Connection Issues:**

- Verify database credentials and permissions
- Check network connectivity
- Ensure correct connection string format

**Python Package Errors:**

- Update pip: `pip install --upgrade pip`
- Reinstall packages: `pip install -r requirements.txt` (if available)
- Use virtual environments to avoid conflicts

**Power BI Connection Problems:**

- Check SQL database is running and accessible
- Verify database user has SELECT permissions
- Use Windows Authentication or SQL authentication as configured

## 📄 License

See the [LICENSE](LICENSE) file for full details.

---
