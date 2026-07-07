<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,45:2563eb,100:14b8a6&height=180&section=header&text=ML%20Real%20Estate%20Pricing&fontColor=ffffff&fontSize=34&fontAlignY=38&desc=Model%20comparison%20%2B%20ONNX%20export%20for%20property%20price%20prediction&descAlignY=58&descSize=15&animation=fadeIn" alt="ML Real Estate banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--learn-f7931e?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/CatBoost-ffcc00?style=flat-square&logoColor=black" alt="CatBoost" />
  <img src="https://img.shields.io/badge/XGBoost-0066cc?style=flat-square&logoColor=white" alt="XGBoost" />
  <img src="https://img.shields.io/badge/LightGBM-9acd32?style=flat-square&logoColor=black" alt="LightGBM" />
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005ce6?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
</p>

## About

Machine learning pipeline that trains a property price prediction model on real Chelyabinsk real estate listings, compares multiple regression approaches, and exports the best model to ONNX for production use.

The dataset comes from the [CIAN Real Estate Parser](https://github.com/vladiiiiiii/cian_parser), and the exported model is served inside the [RealtorConnect Backend](https://github.com/vladiiiiiii/Realtor-connect-backend) as part of the app's price estimation feature.

## Dataset

- Source: real listings scraped from cian.ru (Chelyabinsk region)
- 1,202 listings after cleaning and outlier filtering
- Features: address, rooms, area, floor, housing type, coordinates
- Target: listing price

## Models Compared

Eight regression models were trained and evaluated on the same dataset:

| Model | Notes |
|---|---|
| Linear Regression | Baseline |
| Ridge | L2-regularized linear baseline |
| Lasso | L1-regularized linear baseline |
| Random Forest | Tree ensemble baseline |
| Gradient Boosting | Sklearn implementation |
| XGBoost | Gradient boosting |
| LightGBM | Gradient boosting |
| **CatBoost** | **Final model — best performance** |

## Validation

Cross-validation used **GroupKFold**, grouped by listing address, to prevent listings from the same building or street from leaking between train and validation folds — a more realistic estimate of how the model performs on genuinely unseen properties.

## Final Model Performance

**CatBoost**
- MAPE: **17.04%**
- R²: **0.76**

## Export & Deployment

The final CatBoost model is exported to **ONNX** format and loaded directly inside the ASP.NET Core backend via `Microsoft.ML.OnnxRuntime` — no separate Python inference service is needed in production. The backend combines the model's prediction with a hybrid comparison against similar listings for the final price estimate shown to users.

## Project Structure

```
ML-real_estate/
├── data/                  # Processed listing datasets (from cian_parser)
├── notebooks/             # EDA, model training, model comparison
├── models/                # Trained model artifacts (.onnx, .pkl)
└── requirements.txt
```

## Getting Started

```bash
git clone https://github.com/vladiiiiiii/ML-real_estate.git
cd ML-real_estate
pip install -r requirements.txt
```

Run the training notebook to reproduce the model comparison and export the final CatBoost model to ONNX.

## Related Repositories

- [CIAN Real Estate Parser](https://github.com/vladiiiiiii/cian_parser) — collects and cleans the training data
- [RealtorConnect Backend](https://github.com/vladiiiiiii/Realtor-connect-backend) — serves this model in production

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,55:2563eb,100:0f172a&height=100&section=footer" alt="Footer" />
</p>
