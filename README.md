Medical Tourism Platform Analysis

Project Description

This repository contains the complete data analysis for the development of a multilingual AI-powered platform for medical tourism. The analysis includes survey data from 95 Russian medical tourism experts (2025–2026) and provides empirical evidence for platform design decisions.

Repository Structure

.
├── notebooks/
│   └── medical_tourism_analysis.ipynb
├── data/
│   └── cleaned_survey_with_features.csv
├── output/
├── requirements.txt
└── README.md

How to Run

Clone the repository: git clone https://github.com/tarasenkoelvira-pixel/medical-tourism-platform-analysis.git then cd medical-tourism-platform-analysis

Create and activate a virtual environment: python -m venv venv then source venv/bin/activate (on Windows: venv\Scripts\activate)

Install dependencies: pip install -r requirements.txt

Launch Jupyter Notebook: jupyter notebook

Open notebooks/medical_tourism_analysis.ipynb and run all cells.

Methodology

Sample: 95 Russian medical tourism experts (purposive sampling)

Data collection: Structured survey (2025–2026)

Statistical methods: Mann-Whitney U test, Spearman correlation, K-Means clustering

Key variables: willingness_score, competency_count, foreign_patient_encoded

Key Findings

Digital demand: Telemedicine (67.4%), document automation (54.7%), mobile apps (50.5%)

Willingness: Mean score 1.56/2, 63.2% fully ready to participate

State support: 81.0% affirm need for government backing

Competency demand: Service management (80.0%), international marketing (76.8%)

User clusters: 4 distinct segments identified for AI personalization

Hypothesis: Multilingual interface + personalization increases user satisfaction (Mann-Whitney U = 1349.0, p = 0.0097)

Hypothesis Tested

H₁: The combined implementation of multilingual interfaces and personalized recommendations has a significant positive impact on user satisfaction. Result: Supported (U = 1349.0, p = 0.0097). Conclusion: The null hypothesis is rejected in favour of the alternative hypothesis.

Author

Elvira Tarasenko – Master student, HSE University (2026). Field of study: 01.04.02 Applied Mathematics and Informatics. Master's program: Data Analytics and Social Statistics.

License

MIT