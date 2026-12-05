STAT5720 Final Project: Predicting Criminal Recidivism - An Extension of ProPublica's "Machine Bias Study"

Summary: 
This paper serves to investigate the outcomes of ProPublica’s study when narrowing the definition of a likely recidivist to “High-Risk” classifications only. 

Reproducability Guide:
This repository contains all the files needed to reproduce the the Extension. Simply download the repository locally or clone the github repository by following the instructions below:

A. Download the Respository:
1. Click the green "<> Code" button 
2. Select "Download ZIP" 

B. Clone the Repository:
1. Launch Terminal (macOS/Linux) or Git Bash / Command Prompt (Windows).
2. Enter the following commands to move to the target folder for the repository and clone the repository:
cd [target folder path]
git clone https://github.com/zuchm/STAT5720-Final-Project_Criminal-Recidivism.git

Repository Contents:
This repository contains a copy of all the files from the original ProPublica Respository which can be used to reporduce the ProPublica story "Machine Bias". It also contains an additional Jupyter notebook to reproduce the extension (CompasAnalysis_Extension.ipynb)

ProPublica GitHub Repository: https://github.com/propublica/compas-analysis

ProPublica Story: https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing/

Methodology: https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm/ 

Main Dataset:
compas.db - a sqlite3 database containing criminal history, jail and prison time, demographics and COMPAS risk scores for defendants from Broward County.

