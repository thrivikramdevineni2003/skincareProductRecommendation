# Skin Care Product Recommendation System

This project is an AI-powered web application that analyzes facial images to determine skin type, detect visible skin conditions, and recommend personalized skincare products using deep learning models.

## 🚀 Features

- User Registration and Login
- Facial image upload and preprocessing
- Skin type classification using Xception CNN
- Skin condition detection using YOLOv8
- Product recommendations based on skin type and detected conditions
- SQLite database for data storage
- Real-time analysis and user-friendly UI

## 🧠 Deep Learning Models Used

- Xception (for skin type classification)
- YOLOv5–YOLOv8 (for skin condition detection)

## 📂 Dataset Sources

- Skin Disease Classification Dataset (Kaggle)
- Facial Skincare Images for Skin Type Classification (Kaggle)
- Skincare Product Ingredient Dataset (Kaggle)

## 🛠 Tech Stack

- **Frontend**: HTML, CSS, JavaScript, Bootstrap
- **Backend**: Flask (Python)
- **Database**: SQLite3
- **Machine Learning**: TensorFlow, Keras, Ultralytics YOLO, Scikit-learn
- **Image Processing**: OpenCV, Pillow

## 📦 Installation

```bash
git clone https://github.com/yourusername/skincare-recommendation.git
cd skincare-recommendation
pip install -r requirements.txt
python app.py
```

## 📷 Usage

1. Register or log in to the platform
2. Upload a clear facial image
3. Wait for real-time analysis
4. View your skin type, condition detection, and recommended products

## 📌 Future Enhancements

- AR-based product try-on
- Multilingual support
- Integration with dermatologist APIs

## 📄 License

MIT License
