# Ant's Foolish Dream

> Azure OpenAI 기반 주식 성향 분석 및 맞춤형 종목 추천 서비스

투자 성향(S-MBTI) 진단을 통해 사용자의 성향을 분석하고, AI가 맞춤형 종목을 추천합니다. Azure OpenAI, Azure Blob Storage, 머신러닝 모델을 활용하며, Azure 환경 없이도 로컬에서 완전하게 동작합니다.

---

## 화면 Flow Map

> 실제 구현 화면과 동일한 UI로 제작된 인터랙티브 플로우맵입니다. 아래 링크를 클릭하면 브라우저에서 바로 확인할 수 있습니다.

**[► 화면 Flow Map 보기](https://htmlpreview.github.io/?https://github.com/yeop-2ee/Ant-s-Foolish-Dream/blob/main/ant-s-foolish-dream-flowmap.html)**

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| **투자 성향 분석 (S-MBTI)** | Azure OpenAI 기반 종목별 투자 성향 진단 |
| **맞춤 종목 추천** | 사용자 선호도 분석 후 AI 맞춤 종목 추천 |
| **데이터 암호화** | 모든 분석·추천 결과 Fernet 대칭키 암호화 저장 |
| **로컬 ML 모델** | scikit-learn 기반 로컬 학습·예측 (Azure 없이 동작) |
| **Azure Blob Storage** | 분석 결과 클라우드 저장·조회 (선택) |
| **Azure ML** | 클라우드 ML 모델 예측 (선택) |
| **모델 성능 테스트** | 예측 결과 비교 및 데이터 분석 페이지 |
| **정적 프론트엔드 내장** | 별도 프론트 서버 없이 FastAPI에서 HTML 직접 서빙 |

---

## 서비스 흐름

```
투자 성향 진단 (S-MBTI 설문 응답)
        ↓
AI 성향 분석
  ├─ Azure OpenAI (설정된 경우)
  └─ 로컬 scikit-learn ML (Azure 미설정 시 자동 전환)
        ↓
분석 결과 암호화 저장
  ├─ 로컬 파일 (data/analysis/)
  └─ Azure Blob Storage (선택)
        ↓
맞춤 종목 추천
  ├─ 성향 기반 종목 필터링
  └─ AI 추천 이유 생성
```

---

## 기술 스택

[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)](https://www.python.org)

| 기술 | 버전 | 용도 |
|------|------|------|
| [FastAPI](https://fastapi.tiangolo.com) | 0.104.1 | API 서버 + 정적 파일 서빙 |
| [Uvicorn](https://www.uvicorn.org) | 0.24.0 | ASGI 서버 |
| [Azure OpenAI](https://azure.microsoft.com/products/ai-services/openai-service) | - | LLM 분석·추천 |
| [azure-storage-blob](https://pypi.org/project/azure-storage-blob/) | 12.19.0 | 클라우드 데이터 저장 |
| [azure-ai-ml](https://pypi.org/project/azure-ai-ml/) | 1.11.0 | Azure ML 연동 |
| [openai](https://pypi.org/project/openai/) | 1.12.0+ | OpenAI 호환 클라이언트 |
| [cryptography](https://cryptography.io) | 41.0.7 | Fernet 데이터 암호화 |
| [pandas](https://pandas.pydata.org) | 2.2.0+ | 주식 데이터 처리 |
| [scikit-learn](https://scikit-learn.org) | 1.3.0+ | 로컬 ML 모델 학습·예측 |
| [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) | 2.x | 환경변수 설정 관리 |

---

## 프로젝트 구조

```
Ant-s-Foolish-Dream/
│
├── src/
│   ├── main.py              # FastAPI 앱 진입점·라우팅·정적 파일 서빙
│   ├── config.py            # 환경변수 설정 (pydantic-settings)
│   ├── openai_service.py    # Azure OpenAI 연동 (분석·추천)
│   ├── blob_storage.py      # Azure Blob Storage 업로드·조회
│   ├── ml_service.py        # Azure ML 모델 예측
│   ├── local_ml_service.py  # 로컬 scikit-learn 학습·예측
│   ├── local_storage.py     # 로컬 파일 저장 (data/ 폴더)
│   └── encryption.py        # Fernet 암호화·복호화
│
├── scripts/
│   └── generate_key.py      # 암호화 키 생성 유틸리티
│
├── data/                    # 저장 데이터 (gitignore)
│   ├── analysis/            # 암호화된 분석 결과 (JSON)
│   ├── recommendations/     # 암호화된 추천 결과 (JSON)
│   ├── training/            # CSV·JSON 학습 데이터
│   └── models/              # 학습된 ML 모델
│
├── static/                  # 내장 프론트엔드
│   ├── index.html           # 메인 페이지
│   ├── personality.html     # S-MBTI 진단 페이지
│   ├── details.html         # 모델 성능 테스트 페이지
│   ├── fact.html            # 데이터 비교 분석 페이지
│   └── person_image/        # 성향별 캐릭터 이미지
│
├── .env.example
├── requirements.txt
└── run.py                   # 앱 실행 스크립트
```

---

## 시작하기 (로컬 개발)

### 사전 요구사항

| 항목 | 비고 |
|------|------|
| Python | 3.9+ |
| Azure OpenAI | 선택 — 미설정 시 로컬 ML로 자동 동작 |
| Azure Blob Storage | 선택 — 미설정 시 로컬 파일 저장 |

### 1. 저장소 클론

```bash
git clone <repository-url>
cd Ant-s-Foolish-Dream
```

### 2. 의존성 설치

```bash
pip install -r requirements.txt
```

### 3. 암호화 키 생성

```bash
python scripts/generate_key.py
```

출력된 키를 `.env` 파일의 `ENCRYPTION_KEY`에 등록합니다.

### 4. 환경변수 설정

```env
# Azure OpenAI (선택 — 미설정 시 로컬 ML 사용)
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key
AZURE_OPENAI_API_VERSION=2024-02-15-preview
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4

# Azure Blob Storage (선택)
AZURE_STORAGE_ACCOUNT_NAME=your-storage-account
AZURE_STORAGE_ACCOUNT_KEY=your-storage-key
AZURE_STORAGE_CONTAINER_NAME=stock-data

# Azure Machine Learning (선택)
AZURE_ML_WORKSPACE_NAME=your-workspace-name
AZURE_ML_RESOURCE_GROUP=your-resource-group
AZURE_ML_SUBSCRIPTION_ID=your-subscription-id

# 암호화 키 (필수 — scripts/generate_key.py 로 생성)
ENCRYPTION_KEY=your-base64-fernet-key
```

### 5. 서버 실행

```bash
python run.py
```

또는

```bash
uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload
```

- 서비스: http://localhost:8000
- API 문서 (Swagger): http://localhost:8000/docs

---

## API 엔드포인트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/` | 메인 페이지 |
| GET | `/personality` | S-MBTI 성향 진단 |
| GET | `/details` | 모델 성능 테스트 |
| GET | `/fact` | 데이터 비교 분석 |
| GET | `/health` | 헬스 체크 |
| POST | `/api/analyze` | 주식 성향 분석 |
| POST | `/api/recommend` | 맞춤 종목 추천 |
| GET | `/api/storage/list` | 저장된 파일 목록 조회 |
| GET | `/api/storage/{blob_name}` | 저장된 파일 조회 |

---

## 기능 상세

### Azure 없이 로컬 실행

Azure 환경변수를 설정하지 않으면 자동으로 로컬 모드로 동작합니다.

| Azure 미설정 시 | 로컬 대체 |
|---|---|
| Azure OpenAI | scikit-learn 로컬 ML 모델 |
| Azure Blob Storage | `data/` 폴더 파일 저장 |

### 데이터 암호화

모든 분석·추천 결과는 [Fernet 대칭 암호화](https://cryptography.io/en/latest/fernet/)로 저장됩니다.
`scripts/generate_key.py`로 고유 키를 생성하여 `.env`에 등록하세요.
암호화 키를 분실하면 기존 데이터를 복호화할 수 없으니 안전하게 보관하세요.
