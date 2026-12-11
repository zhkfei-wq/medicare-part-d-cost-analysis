# Paying More for Similar Drugs: Medicare Part D

**QST843 Big Data Analytics for Business | Boston University | Fall 2026 | Team 6**

Team: Linh Le (PM), Anna Wei, Zexuan Wang, Stephanie (Yu-Chien) Chen, Kefei Zhang, Alexander Shah

## Business Problem

Brand-name drugs make up a small share of Medicare Part D claims but most of its spending. This project asks where Part D spending could be reduced for comparable prescribing, and whether high-cost prescribing is linked to provider shortages.

## Data

Five public datasets, joined into a master dataset of about 80.7 million records (2022–2024):

- **CMS Medicare Part D Prescribers** – by provider and drug, and by provider
- **CMS Medicare Part D Spending by Drug**
- **HRSA Health Professional Shortage Areas (HPSA)**
- **HUD USPS ZIP Code Crosswalk** (ZIP to county)

All processing was done in PySpark on a Google Cloud Dataproc cluster.

## Approach

1. Data cleaning, validation and joins
2. Exploratory analysis (Q1–Q5): cost by specialty, brand vs. generic, rural vs. urban, patient income mix
3. Peer benchmark: Ridge Regression estimates each prescriber's expected cost given specialty, state, patient mix and volume
4. Classification: models predicting high-cost prescribers, with and without shortage-area features
5. Clustering: prescriber profiles and high-cost rates by cluster
6. Potential savings from peer review and generic substitution

## Key Findings

- In 2024, brand-name drugs were **15% of claims but 88% of spending**.
- **9.9%** of eligible prescribers (108,554) were flagged as high-cost relative to their specialty–state peers.
- Bringing flagged prescribers in line with peers could save an estimated **$34.3B–$55.0B a year** (before rebates), 12–20% of eligible spending.
- Nurse Practitioners account for **10 of the 15** specialty–state segments with the most excess spending.
- Generic substitution is a smaller lever: **$1.3B–$8.3B**, since 88.8% of brand-name spending has no comparable generic.
- Provider shortage adds almost no predictive value (PR-AUC change ≤ 0.002); rural prescribers are flagged less often than urban ones.

**Recommendation:** start with peer-based reviews of high-cost prescribers (especially urban NPs and PAs), and target generic substitution at a short list of drugs with newly available lower-cost versions.

## Files

- `QST6-Paying-More-for-Similar-Drugs.ipynb` – full analysis notebook with outputs

## How to Run

Open the notebook in JupyterLab on a Google Cloud Dataproc cluster with PySpark. Update the GCS bucket paths to your own bucket before running. The full pipeline is memory-intensive; a multi-node or high-memory cluster is recommended.

## Sources and AI Disclosure

Data sources, references and the Generative AI disclosure are included at the end of the notebook.
