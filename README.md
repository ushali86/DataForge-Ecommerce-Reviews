# DataForge - Multi-Source E-commerce Data Integration

## Project Overview

**DataForge** is a data integration project that combines e-commerce product/review information from three different sources:

1. CSV Dataset
2. REST API
3. Web Scraping

The objective is to bring data from different sources into a **single unified raw dataset** while maintaining source information and applying a clear labeling strategy.

---

## Dataset

The primary dataset used in this project is the **Amazon Reviews dataset** from Kaggle:

**Dataset:** `kritanjalijain/amazon-reviews`

The dataset contains Amazon product reviews with polarity labels.

For this project, a sample of **10,000 records** was used from the training dataset.

---

## Data Sources

### 1. CSV Source

Source: Amazon Reviews Dataset

Records used: **10,000**

Columns:

- `polarity`
- `title`
- `review_text`

The original polarity values were converted into readable sentiment labels.

### 2. API Source

API used:

**Fake Store API**

Records collected: **20**

The API provided product information such as:

- Product name
- Category
- Description
- Price
- Product rating

### 3. Scraped Source

Website used:

**Books to Scrape**

Records scraped: **20**

The scraped data contains product/book information such as:

- Product name
- Category
- Title

---

## Unified Dataset

All three sources were converted into a common schema and combined into one dataset.

### Final Dataset

| Source | Records |
|---|---:|
| CSV | 10,000 |
| API | 20 |
| Scraped | 20 |
| **Total** | **10,040** |

Final dataset contains:

**10,040 rows × 8 columns**

---

## Unified Schema

The final dataset contains the following columns:

| Column | Description |
|---|---|
| `product_name` | Name of the product |
| `category` | Product category |
| `title` | Review/product title |
| `review_text` | Review text or product description |
| `rating` | Product/customer rating when available |
| `review_date` | Review date when available |
| `source` | Data source |
| `label` | Sentiment label |

---

## Labeling Strategy

A source-specific labeling strategy was used.

### CSV Labels

The Amazon Reviews dataset contains polarity values:

- `1` → **Negative**
- `2` → **Positive**

### API Labels

The API does not provide customer review sentiment.

Therefore:

**Label = Unlabeled**

No artificial sentiment labels were assigned.

### Scraped Labels

The scraped website does not provide suitable customer review sentiment information.

Therefore:

**Label = Unlabeled**

This avoids creating misleading labels.

---

## Label Distribution

| Label | Records |
|---|---:|
| Positive | 4,903 |
| Negative | 5,097 |
| Unlabeled | 40 |

The CSV sample is reasonably balanced between positive and negative reviews.

---

## Data Quality Checks

The CSV source was checked for:

- Missing values
- Duplicate rows
- Data types
- Label distribution
- Unique polarity values

Results for the 10,000-record CSV sample:

- Missing values: **0**
- Duplicate rows: **0**
- Polarity values: **1, 2**

The final unified dataset intentionally contains missing values for fields that were not available from certain sources.

---

## Data Integration Process

The project followed these steps:

```text
Amazon Reviews CSV
        |
        v
   Data Inspection
        |
        v
   Label Conversion
        |
        +--------------------+
                             |
Fake Store API               |
        |                    |
        v                    |
 Product Collection          |
        |                    |
        +--------------------+
                             |
Books to Scrape              |
        |                    |
        v                    |
 Web Scraping                |
        |                    |
        +--------------------+
                             |
                             v
                  Common Data Schema
                             |
                             v
                    Data Concatenation
                             |
                             v
              Unified Raw Dataset
                             |
                             v
             DataForge_Unified_Raw_Dataset.csv
