# aimltask-6
Task 6: K-Nearest Neighbors (KNN) Classification
# 🌸 K-Nearest Neighbors (KNN) Classification - Iris Dataset

## 📌 Task
Implemented **K-Nearest Neighbors (KNN)** classifier on the Iris dataset to:
- Normalize features
- Train KNN with different values of K
- Evaluate accuracy, confusion matrix
- Visualize decision boundaries

---

## 🚀 Steps
1. Loaded the **Iris dataset** from Kaggle/GitHub.
2. Normalized features using **StandardScaler**.
3. Split dataset into train (80%) and test (20%).
4. Trained KNN for `K = 1 → 20` and found the best K.
5. Evaluated using **accuracy, confusion matrix, classification report**.
6. Plotted **decision boundaries** (using 2D features for visualization).

---

## 📊 Results
- Best **K value**: `X` (varies per run, usually ~5–7)
- Accuracy achieved: `~95–97%`
- Confusion matrix shows excellent classification.

---

## 📈 Visualizations
- Accuracy vs K plot  
- Confusion Matrix heatmap  
- Decision Boundary plot (2D visualization with SepalLength & SepalWidth)

---

## ❓ Interview Questions & Answers
**1. How does the KNN algorithm work?**  
KNN classifies a data point based on the majority label of its *K nearest neighbors* using a distance metric (e.g., Euclidean).

**2. How do you choose the right K?**  
By experimenting (cross-validation). Small K → sensitive to noise; large K → smoother boundaries but may underfit.

**3. Why is normalization important in KNN?**  
Because KNN relies on distance metrics, features with larger scales would dominate if not normalized.

**4. What is the time complexity of KNN?**  
Training: **O(1)** (lazy learner).  
Prediction: **O(N × D)** per test sample (N = training points, D = dimensions).

**5. What are pros and cons of KNN?**  
Pros: Simple, non-parametric, good for small datasets.  
Cons: Slow for large datasets, sensitive to irrelevant features & noise.

**6. Is KNN sensitive to noise?**  
Yes, noisy points can mislead nearest neighbor classification, especially for small K.

**7. How does KNN handle multi-class problems?**  
Naturally supports multi-class by majority voting among neighbors.

**8. What’s the role of distance metrics in KNN?**  
Defines "closeness" of points. Common: Euclidean, Manhattan, Minkowski. Choice affects classification.

---

## 🛠 Tools Used
- Python 🐍  
- Pandas, Numpy  
- Scikit-learn  
- Matplotlib, Seaborn  


