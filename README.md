# Audit Intelligence & Risk Prioritization Platform

An end-to-end data engineering, machine learning, and generative AI platform for risk-based internal audit prioritization.

## Project Objectives

- Predict branch-level audit risk using machine learning.
- Prioritize audit engagements based on risk indicators.
- Explain model predictions and contributing factors.
- Build a RAG-powered audit policy assistant.
- Monitor ML and GenAI performance.
- Deliver actionable insights through Power BI.

## Solution Architecture

### Microsoft Fabric — Data and Analytics Platform
- OneLake for centralized data storage.
- Fabric Lakehouse for Bronze, Silver, and Gold data layers.
- Data Factory for ingestion and orchestration.
- Fabric Notebooks for Python and PySpark transformations.
- Fabric Data Science for data exploration and experimentation.
- Power BI for semantic models, dashboards, and reporting.

### Azure AI — Machine Learning and Generative AI
- Azure Machine Learning for model training, tracking, deployment, and monitoring.
- MLflow for experiment tracking.
- Microsoft Foundry for generative AI applications and evaluations.
- Azure AI Search for retrieval-augmented generation (RAG).

### Engineering and Automation
- Python and Git.
- Azure CLI and Bicep.
- GitHub Actions for CI/CD.
- Automated testing and model evaluation.

## Technology Stack

Microsoft Fabric | OneLake | Lakehouse | Data Factory | Python | PySpark | Power BI | Azure Machine Learning | MLflow | Microsoft Foundry | Azure AI Search | GitHub Actions

## Repository Structure

- data/ — Dataset storage
- notebooks/ — Exploratory analysis and experiments
- src/ — Machine learning source code
- pipelines/ — Data and ML workflows
- configs/ — Configuration files
- genai/ — Generative AI and RAG components
- app/ — Application components
- tests/ — Automated tests
- infrastructure/ — Azure infrastructure definitions
- docs/ — Project documentation

## Data Privacy

This project uses synthetic data exclusively. It does not contain actual customer records, bank transactions, internal audit reports, or confidential institutional information.

This is an educational portfolio project, not a production banking risk assessment system.

## Project Status

Initial repository setup and architecture definition.

## Author

GitHub: [@theivan27](https://github.com/theivan27)
