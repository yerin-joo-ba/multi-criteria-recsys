# Multi-Criteria Review-based Recommender System

본 프로젝트는 Olive Young 몰의 제품 리뷰 데이터를 활용하여  
**다중 평점 기준(Multi-Criteria)** 기반의 추천 시스템을 구현한 개인 연구 프로젝트입니다.

## 🔍 프로젝트 개요

- 리뷰 텍스트, 제품 평점, 사용자 데이터를 바탕으로  
  단일 총평점 기반 추천의 한계를 보완하고자 하였습니다.
- 사용자-제품 매칭을 위한 Autoencoder 기반의 추천 모델을 설계하고,
  각 평점 항목(제품력, 향, 제형 등)을 입력으로 활용한 회귀 구조를 도입하였습니다.

## ⚙️ 사용 기술

- Python, Keras, TensorFlow, Scikit-learn, Pandas, Matplotlib
- 모델 구조 참고:  
  Bougteb, Yahya, et al. (2021). *A Deep Autoencoder Based Multi-Criteria Recommender System*. Springer.

## 🧾 데이터 설명

- 직접 크롤링한 **Olive Young 리뷰 데이터**
- 평점 항목: 총평점, 제품력, 향, 제형 등
- 텍스트 리뷰 포함

![예시 이미지](images/data_example.png)

## 🧪 프로젝트 진행 과정

- **데이터 전처리 및 피처 구성**
  - 리뷰 텍스트 정제 및 TF-IDF 기반 벡터화
  - 다중 평점 항목을 분리하여 개별 입력 피처 구성
  - 이상치 제거 및 결측치 보정

- **모델 설계 및 구현**
  - Autoencoder 기반 잠재 피처 압축
  - MLP 회귀 구조 설계 및 Keras로 학습
  - 사용자-제품 행렬 예측

- **실험 및 성능 비교**
  - RMSE, Precision@K 기반 성능 비교
  - 단일 평점 모델 대비 약 15% 성능 향상 확인

## 📁 파일 구성

| 파일명 | 설명 |
|--------|------|
| `AE_MLP_0504_Final.ipynb` | 전체 학습 및 평가 코드를 포함한 Jupyter Notebook |
| `images/` | 예시 이미지 포함 폴더 |
| `README.md` | 본 문서 |


