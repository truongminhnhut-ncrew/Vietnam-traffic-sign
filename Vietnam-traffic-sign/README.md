## Installation
### 1. Tạo môi trường Python

```bash
python -m venv venv
venv\\Scripts\\activate   
```
### 2. Cài đặt các thư viện cần thiết

```bash
pip install -r requirements.txt
```

### 3. Tải dataset (nếu dùng Roboflow / Kaggle)
* Roboflow: chỉnh link API trong file `download_dataset.py`
* Kaggle: tải thủ công hoặc dùng `kagglehub`
### 4. Train model
```bash
python train.py
```
### 5. Kết quả sẽ được lưu trong `runs/detect/...`
# Traffic Sign Detection
Dự án này sử dụng YOLO để huấn luyện mô hình phát hiện biển báo giao thông Việt Nam.
## Cấu trúc thư mục

```
project/
├── data/
│   └── dataset/
│       ├── train/
│       ├── val/
│       └── test/
├── src/
│   ├── train.py
│   ├── config.py
│   ├── utils/
│   └── ...
├── runs/
│   └── detection/
├── README.md
└── requirements.txt
```

## Hướng dẫn cài đặt

```bash
pip install -r requirements.txt
```

## Huấn luyện mô hình

```bash
python src/train.py
```

## Installation

### 4. Tải dataset (nếu dùng Roboflow / Kaggle)

* Roboflow: chỉnh link API trong file `download_dataset.py`
* Kaggle: tải thủ công hoặc dùng `kagglehub`

### 5. Train model

```bash
python train.py
```
### 6. Kết quả sẽ được lưu trong `runs/detect/...`
# Traffic Sign Detection
Dự án này sử dụng YOLO để huấn luyện mô hình phát hiện biển báo giao thông Việt Nam.
## Cấu trúc thư mục

```
project/
├── data/
│   └── dataset/
│       ├── train/
│       ├── val/
│       └── test/
├── src/
│   ├── train.py
│   ├── config.py
│   ├── utils/
│   └── ...
├── runs/
│   └── detection/
├── README.md
└── requirements.txt
```
## Kết quả
Tất cả ảnh như `results.png`, `P_curve.png`, `PR_curve.png`, `R_curve.png`, `labels_correlogram.jpg` được lưu trong thư mục `runs/detect/...` sau khi train.
## Run Prediction
### 1. Dự đoán từ file ảnh / video
```bash
python -m src.pipeline.predict
```
### 2. Realtime với webcam
```bash
python -m src.pipeline.real_time_predict
```
### 3. Realtime + SORT tracking (ổn định hơn)
```bash
python -m src.pipeline.real_time_predict_smooth_advanced
```
## Kết quả
Tất cả ảnh như `results.png`, `P_curve.png`, `PR_curve.png`, `R_curve.png`, `labels_correlogram.jpg` được lưu trong thư mục `runs/detect/...` sau khi train.
