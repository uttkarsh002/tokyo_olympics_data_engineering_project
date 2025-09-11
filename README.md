# 🏅 Tokyo Olympic Data Engineering Project on Azure

End-to-end **Azure Data Engineering Project** using Olympic Games dataset. This project demonstrates how to build a modern data pipeline on Azure Cloud — from raw data ingestion to analytics and visualization.

---

## 📌 Project Overview

**Architecture Flow**:
```
GitHub (Olympic Data) → Azure Data Factory → Azure Data Lake Gen2 (Raw)
→ Azure Databricks (Transformation) → Azure Data Lake Gen2 (Transformed)
→ Azure Synapse Analytics → Power BI
```

**Key Steps**:
1. **Data Ingestion**: Extract Olympic datasets (Athletes, Coaches, Medals, Teams, Gender entries) from GitHub/Kaggle.
2. **Data Storage**: Store raw CSVs in Azure Data Lake Gen2 (`/raw-data`).
3. **Data Transformation**: Use Spark on Azure Databricks to clean, deduplicate, and standardize data. Save to `/transformed-data`.
4. **Data Analysis**: Query transformed data in Azure Synapse Analytics.
5. **Visualization**: Connect Synapse to Power BI dashboards.

---

## 🛠️ Azure Services Used

| Service | Purpose |
|---------|---------|
| **Azure Data Factory** | Orchestrate ingestion pipelines from GitHub to Data Lake |
| **Azure Data Lake Storage Gen2** | Store raw & transformed datasets |
| **Azure Databricks (Spark)** | Data transformation, schema correction, deduplication |
| **Azure Synapse Analytics** | Query and analyze transformed data with SQL |
| **Power BI** | Create dashboards and visualizations |
| **Azure Active Directory (App Registration)** | Secure authentication between Databricks & Data Lake |
| **Azure Key Vault** | (Optional) Store secrets securely |

---

## 📂 Repository Structure

```
├── data/                  # Sample Olympic datasets (CSV)
├── notebooks/             # Databricks notebooks (PySpark)
├── pipelines/             # ADF pipeline JSON templates
├── diagrams/              # Architecture diagrams (.drawio / .png)
└── README.md              # Project documentation
```

---

## 🚀 Setup & Implementation

### 1. Prerequisites
- Azure free trial account ($200 credits, 12-month free tier)
- Basic knowledge of Python, SQL, Spark
- Install [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) (optional)

### 2. Create Azure Resources
- **Storage Account**: Enable *Hierarchical Namespace* for Data Lake Gen2.
- **Data Factory**: Build pipelines to copy CSVs from GitHub → Data Lake.
- **Databricks Workspace**: Spin up cluster & mount storage using Service Principal.
- **Synapse Analytics**: Connect to transformed datasets & create SQL tables.
- **Power BI**: Connect to Synapse endpoint for reporting.

### 3. Example: Mount Storage in Databricks
```python
configs = {
  "fs.azure.account.auth.type": "OAuth",
  "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
  "fs.azure.account.oauth2.client.id": "<client-id>",
  "fs.azure.account.oauth2.client.secret": "<client-secret>",
  "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<tenant-id>/oauth2/token"
}

dbutils.fs.mount(
  source = "abfss://tokyoolympicdata@<storage-account>.dfs.core.windows.net/",
  mount_point = "/mnt/tokyoolympic",
  extra_configs = configs
)
```

### 4. Example: Transform Data in Spark
```python
from pyspark.sql.functions import col

# Load athletes dataset
athletes = spark.read.csv("/mnt/tokyoolympic/raw-data/athletes.csv", header=True)

# Transformations
athletes_clean = (athletes
    .dropDuplicates()
    .withColumn("Year", col("Year").cast("int"))
)

# Save cleaned data
athletes_clean.repartition(1).write.mode("overwrite").parquet("/mnt/tokyoolympic/transformed-data/athletes")
```

### 5. Example: Query in Synapse
```sql
-- Find countries with most gold medals
SELECT Country, SUM(Gold) AS Total_Gold
FROM olympic_medals
GROUP BY Country
ORDER BY Total_Gold DESC;
```

---

## 📊 Visualization
- Connect **Power BI** to Synapse SQL endpoint
- Build dashboards: Medal counts by country, gender participation, athlete stats

---

## 🧹 Cleanup
To avoid Azure charges after the trial:
- Delete Databricks workspace
- Delete Synapse Analytics
- Delete Data Factory
- Delete Storage Account
- Delete Resource Group

---

## 📎 References
- [Azure Data Factory Docs](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
- [Azure Databricks Docs](https://learn.microsoft.com/en-us/azure/databricks/)
- [Azure Synapse Docs](https://learn.microsoft.com/en-us/azure/synapse-analytics/)
- [Olympics Dataset (Kaggle)](https://www.kaggle.com/)

---

💡 *This project is intended for learning purposes: to practice building modern data pipelines on Azure Cloud.*
