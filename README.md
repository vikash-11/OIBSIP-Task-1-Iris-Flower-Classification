# OIBSIP-Task-1-Iris-Flower-Classification
Project Description
This project demonstrates a classic machine learning classification task using the famous Iris flower dataset. The goal is to train a model that can accurately classify Iris flowers into one of three species—setosa, versicolor, or virginica—based on their sepal and petal measurements.

The dataset used, Iris.csv, contains the following attributes for 150 samples:

SepalLengthCm: The length of the sepal in centimeters.

SepalWidthCm: The width of the sepal in centimeters.

PetalLengthCm: The length of the petal in centimeters.

PetalWidthCm: The width of the petal in centimeters.

Species: The species of the Iris flower.

The project uses a Support Vector Machine (SVM) classifier from the popular scikit-learn library in Python to perform the classification.

Code and Methodology
The project's core logic is contained within the svm_iris_classifier.py file. The script performs the following steps:

Data Loading: The Iris.csv file is loaded into a pandas DataFrame.

Data Preprocessing: The data is prepared by separating the features (measurements) from the target variable (species). The species names are encoded into numerical labels, a necessary step for machine learning algorithms.

Model Training: The dataset is split into training and testing sets to ensure the model can be evaluated on unseen data. A linear Support Vector Machine (SVM) is then trained on the training data.

Model Evaluation: The trained model's performance is evaluated using the test set, and its accuracy is calculated and printed to the console.

Prediction: The script demonstrates how to use the trained model to predict the species of a new, single Iris flower.

How to Run the Code
To run this project, you will need to have Python and the following libraries installed:

pandas

scikit-learn

numpy

You can install these dependencies using pip:

pip install pandas scikit-learn numpy

Once the dependencies are installed, place the svm_iris_classifier.py script and the Iris.csv file in the same directory. Then, run the script from your terminal:

python svm_iris_classifier.py

The script will output the model's accuracy and the predicted species for a sample flower. It will also generate a new CSV file, iris_classification_results.csv, which contains the full results of the model's predictions on the test set.

File Structure
README.md: This file.

Iris.csv: The dataset containing the Iris flower measurements.

svm_iris_classifier.py: The Python script for data loading, model training, and classification.

iris_classification_results.csv: (Generated after running the script) The results of the model's predictions on the test set.
