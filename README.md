# Molecular Solubility Predictor using ML & RDKit 🚀🧪

This repository contains a complete data-driven Cheminformatics pipeline that handles chemical data preprocessing, molecular feature extraction, and Machine Learning modeling to predict aqueous molecular solubility ($\text{LogS}$).

## 📋 Project Overview
Predicting a molecule's solubility is a critical baseline test in physical chemistry and computer-aided drug discovery (CADD). Using the benchmarking **Delaney Solubility Dataset**, this project replaces traditional computational physics with an end-to-end Python pipeline to screen and predict molecular properties directly from text representations.

## 🛠️ Tech Stack & Tooling
* **Core Language:** Python 3
* **Cheminformatics Library:** RDKit
* **Machine Learning Framework:** Scikit-Learn
* **Data Engineering:** Pandas, NumPy
* **Visualization:** Matplotlib

## 🧬 End-to-End Workflow
1. **Data Ingestion & Cleaning:** Automated loading of the Delaney dataset from deep learning repositories using Pandas and verifying data integrity.
2. **Feature Engineering (SMILES to Numbers):** Converting raw **SMILES strings** into concrete RDKit molecule objects, which are then vectorized into **2048-bit Morgan Fingerprints (ECFP4)**.
3. **Model Training:** Splitting data into an 80/20 Train/Test ratio and training an ensemble **Random Forest Regressor** model.
4. **Evaluation:** Validating predictive performance using Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and $R^2$ metrics.

## 📊 Performance Metrics & Results
The optimized Random Forest architecture achieved robust predictive accuracy on the unseen test set:
* **$R^2$ Score:** `0.71` (Explains 71% of the variance in molecular solubility)
* **Mean Squared Error (MSE):** `1.37`
* **Root Mean Squared Error (RMSE):** `1.17`

### Actual vs. Predicted Solubility Plot
The pipeline generates a scatter plot benchmarking the model's performance against a perfect diagonal $y=x$ baseline, demonstrating tight convergence across diverse chemical structures.

## 💻 How to Run Local Setup
1. Clone this repository:
```bash
   git clone https://github.com/tolaram-kewatiya-hub/molecular-solubility-predictor.git
