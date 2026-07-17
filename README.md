from pathlib import Path

readme = """# Amazon Customer Review Intelligence & Product Risk Analytics

An end-to-end Natural Language Processing (NLP) analytics project that converts large volumes of Amazon product reviews into actionable customer, product-quality, and operational insights.

The solution analyses review sentiment, identifies recurring complaint themes, detects high-risk reviews, and prepares structured outputs for business reporting and decision-making.

## Project overview

Online retailers receive thousands of unstructured customer reviews, making manual monitoring slow, inconsistent, and reactive. Important warning signs—such as product defects, charging failures, poor usability, misleading descriptions, and delivery issues—can remain hidden until they affect customer trust and brand reputation.

This project develops a customer review intelligence pipeline that:

- Processes and validates large-scale review data
- Cleans and prepares unstructured text for NLP analysis
- Classifies sentiment using VADER
- Evaluates model performance against rating-derived labels
- Identifies recurring complaint themes using Latent Dirichlet Allocation (LDA)
- Flags high-risk reviews for operational follow-up
- Exports analytical outputs for Power BI and Streamlit reporting

## Dataset

The project uses the Datafiniti Amazon Consumer Reviews dataset.

- Raw records: **34,660**
- Raw variables: **21**
- Records after core cleaning: **34,626**
- Records after text preprocessing: **34,622**
- Main data types:
  - Unstructured customer review text
  - Star ratings
  - Review dates
  - Product names and categories
  - Brand and ASIN identifiers

The raw dataset is not included in this repository. Users should obtain the dataset separately and update the file path in the notebook.

## Business questions

1. What is the overall distribution of customer sentiment?
2. Which recurring product and service issues drive negative reviews?
3. Which reviews should be prioritised for customer-service or quality-assurance action?
4. How can unstructured review text be converted into structured, decision-ready information?
5. What model limitations must be addressed before production deployment?

## Analytical workflow

### 1. Data ingestion and schema validation

The pipeline imports the review dataset and validates the availability of critical variables, including review text, ratings, review dates, product names, brands, categories, and ASINs.

### 2. Data quality assessment

The analysis checks:

- Missing review text
- Missing ratings
- Duplicate review-rating combinations
- Mixed data types
- Invalid or incomplete records

Rows missing core text or rating fields are removed before modelling.

### 3. Exploratory data analysis

The project examines:

- Rating distribution
- Review-length distribution
- Sentiment class balance
- Complaint-review characteristics

The dataset is highly imbalanced, with positive reviews forming the majority of observations.

### 4. Text preprocessing

Text preparation includes:

- Lowercasing
- URL and special-character removal
- Tokenisation
- Stop-word removal
- Negation preservation
- Lemmatization

Two text versions are retained:

- Original text for VADER, because punctuation, emphasis, and negation influence sentiment
- Cleaned and lemmatised text for topic modelling

### 5. Ground-truth sentiment labels

Star ratings are converted into proxy sentiment labels:

- 4–5 stars: Positive
- 3 stars: Neutral
- 1–2 stars: Negative

These labels are used to evaluate the sentiment classifier.

### 6. Sentiment classification

VADER assigns a compound sentiment score to each review and classifies it as positive, neutral, or negative.

### 7. Model evaluation

The prototype achieved:

- Overall accuracy: **87.4%**
- Positive-class F1-score: **0.94**
- Negative-class F1-score: **0.245**

Although overall accuracy is high, the low negative-class F1-score shows that the model does not yet meet the planned target for reliable complaint detection. This is mainly caused by class imbalance, differences between written sentiment and star ratings, and the limitations of a rule-based lexicon model.

### 8. Complaint topic modelling

Complaint-related reviews are vectorised using `CountVectorizer` and analysed with a six-topic LDA model.

Identified themes include:

- Kindle and Fire device experience
- Tablet applications and usability
- Alexa and Echo functionality
- Tablet performance and slow response
- Charging and purchase dissatisfaction
- Fire Stick and streaming-device issues

A broader Emotional AI analysis also highlighted:

- Battery and power issues
- Build quality and durability
- Products not matching descriptions
- Charging and connectivity failures
- Delivery and packaging concerns
- Perceived value and financial dissatisfaction

### 9. High-risk review detection

The pipeline combines sentiment, rating, and complaint indicators to prioritise reviews that may require attention from:

- Customer service
- Product management
- Quality assurance
- Supplier management
- Brand and reputation teams

### 10. Export and reporting

Structured analytical outputs can be exported to CSV for use in:

- Power BI dashboards
- Streamlit applications
- Customer issue queues
- Weekly insight reports
- Product-risk monitoring

## Key findings

- Customer feedback is strongly positively skewed, making accuracy alone an unreliable measure of complaint-detection quality.
- Negative reviews tend to contain richer and more detailed descriptions of product defects.
- Battery life, charging reliability, device usability, product performance, and perceived value are recurring sources of dissatisfaction.
- Negation phrases such as “not work,” “not long,” and “not user friendly” are important linguistic signals.
- Automated topic modelling can convert large volumes of unstructured feedback into interpretable issue categories.
- Human review remains necessary for high-risk cases and ambiguous sentiment.

## Tools and technologies

- Python
- Pandas
- NumPy
- NLTK
- VADER Sentiment
- Scikit-learn
- CountVectorizer
- Latent Dirichlet Allocation
- Matplotlib
- Google Colab
- Power BI
- Streamlit
- GitHub

## Repository structure

```text
amazon-review-intelligence/
│
├── notebooks/
│   └── amazon_review_intelligence.ipynb
├── app/
│   └── streamlit_app.py
├── dashboards/
│   └── powerbi_dashboard.pbix
├── data/
│   ├── README.md
│   └── sample_reviews.csv
├── outputs/
│   ├── sentiment_results.csv
│   ├── complaint_topics.csv
│   └── high_risk_reviews.csv
├── requirements.txt
├── .gitignore
└── README.md
