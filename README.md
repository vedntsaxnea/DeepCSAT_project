# DeepCSAT: E-Commerce Customer Satisfaction (CSAT) Score Prediction

This project uses an Artificial Neural Network (ANN) built with Keras/TensorFlow to predict e-commerce Customer Satisfaction (CSAT) scores (rated 1-5).

By analyzing customer interaction data—such as channel, category, item price, and agent tenure—this model provides a tool for businesses to monitor service quality and proactively identify areas for improvement.

### Key Features:

* **Model:** A multi-class classification ANN built in Keras/TensorFlow.
* **Data Processing:** Features are engineered from timestamps (e.g., response time) and preprocessed using a Scikit-learn pipeline (StandardScaler, OneHotEncoder).
* **Local Deployment:** A simple, interactive web app built with Streamlit (`app.py`) to load the trained model and make live predictions.
* **Analysis:** A Jupyter/Colab notebook (`notebook.ipynb`) contains the full workflow, from data cleaning and feature engineering to model training and evaluation.
