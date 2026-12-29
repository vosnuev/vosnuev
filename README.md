<div align="center">

# 전하영

### WHY NOT? 
### AI 기능을 검증 가능한 서비스로 연결하는 개발자

RAG·Agent·ML 모델을 API, 데이터 흐름, 사용자 화면에 연결하고  
평가·테스트·실패 분석을 통해 실제로 동작하는 서비스로 만듭니다.
</div>

## 🎯 한눈에 보기

- **어떻게 일하나** - 결과를 숫자와 테스트로 확인하고, 틀린 이유를 유형으로 나눠 다음 개선 순서를 정합니다
- **어떻게 생각하나** - 모델·도구를 "실패 비용"과 "제품이 출력을 쓰는 방식"으로 고릅니다
- **어떤 환경에 맞나** - 답변 신뢰성이 중요한 LLM·RAG 서비스 팀, 기획부터 배포까지 맡아야 하는 작은 팀

| 역량 | 보이는 모습 | 대표 근거 |
| --- | --- | --- |
| **LLM 평가·검증 설계** | 결과를 숫자와 테스트로 확인 | [옆집손주](https://github.com/vosnuev/elderly-legal-rag) 360문항 × 12조합 벤치마크 · [OWM RAG](https://github.com/vosnuev/owm-myeongdong-rag) 테스트 126개 |
| **실패 원인 분석** | 점수보다 "왜·어디서 틀렸는지"를 먼저 봄 | [옆집손주](https://github.com/vosnuev/elderly-legal-rag) 오답 405건 → 8유형 · [COZY](https://github.com/vosnuev/fashion-recommend-coordi) 오차 편향으로 측정 오류 발견 (MAE 11.6 → 1.5cm) |
| **환각 억제·RAG 설계** | 답의 범위부터 막고 추측하지 않음 | [OWM RAG](https://github.com/vosnuev/owm-myeongdong-rag) "자료에 없으면 없다" 규칙, 확인 못 한 243건 사유 기록 |
| **비즈니스 기준 모델링** | 오류 비용과 제품 구조로 지표 선택 | [CEO](https://github.com/vosnuev/CEO) 미탐 비용 기준 임계값 0.32 · [COZY](https://github.com/vosnuev/fashion-recommend-coordi) 모델 7종 비교 |
| **백엔드·API·배포** | 모델을 실제 서비스 흐름까지 연결 | [COZY](https://github.com/vosnuev/fashion-recommend-coordi) DB 행 잠금 · [Trial Manager](https://github.com/vosnuev/trial-manager) 자체 호스팅 이전, 결정 기록 9건 |
| **현장 문제 정의** | 사용자 업무에서 출발해 구조를 바꿈 | [근태 프로세스 개선](https://github.com/vosnuev/schoolconnect-attendance) 월 마감 누락률 80% → 5% |

## 🚀 Projects

### 1. [COZY; AI 패션 추천 서비스](https://github.com/vosnuev/fashion-recommend-coordi)

- **성과**
  - 모델 **7종 비교**
  - Django 테스트 **65개 통과**
  - 6인 팀 서비스 평가 **1위**
  - 개인 우수수료자 **30명 중 2명**
- **목적**
  - 신체치수·보유 의류·취향 기반 AI 코디 추천 서비스 구현
- **나의 역할**
  - 신체치수 모델 비교 및 inference API 계약 설계
  - 공유 옷장 도메인·권한 흐름 구현
  - AI·백엔드·프론트엔드 파트 간 연결
- **사용 기술**
  - scikit-learn(HistGradientBoosting) - 정확도가 같은 후보 중 학습 범위 밖 체형도 값을 만들 수 있어서
  - Qdrant - 한국어 질의용 텍스트 벡터와 이미지 벡터를 named vector로 한 포인트에 함께 저장하려고
  - Django REST Framework·PostgreSQL - 공유 옷장의 권한·상태를 API로 다루고, 동시 입장을 DB 행 잠금으로 막으려고
  - Infisical - 6인 팀이 같은 환경변수로 docker compose를 띄우도록 비밀값을 한 곳에서 관리하려고

| 시행착오·문제 | 판단·고려한 점 | 해결 방법 |
| --- | --- | --- |
| - 상위 모델들의 정확도가 사실상 동률<br>- 모델별 출력 형식 차이 | - KNN(1.915cm)과 HGB(1.920cm)의 차이는 줄자 눈금보다 작음<br>- 그래서 기준을 "학습 범위 밖 체형에서 어떻게 틀리는가"로 바꿈 (KNN은 이웃 평균이라 범위 밖 값을 못 만듦) | - 모델 7종을 같은 test 1,000명으로 비교 후 HistGradientBoosting 선택<br>- inference 출력 계약 표준화 |
| - 다리 길이 오차가 한 방향으로만 쏠림 | - MAE(11.613)와 편향(−11.612)이 거의 같음<br>- 무작위 오차가 아니라 다른 양을 재고 있다는 신호로 판단 | - 3D 정답과 대조해 측정 정의 교체<br>- MAE **11.613cm → 1.537cm** |
| - 공유 기능의 권한·동시성 기준 부재 | - 동시 입장 시 정원 초과·중복 참여가 생길 수 있음<br>- 업로드 도중 기기 로컬 상태가 사라질 수 있음 | - 초대·탈퇴·방장 위임 상태 정의<br>- `select_for_update` 행 잠금, 예약을 DB로 이전<br>- Django 테스트 기반 검증 |

---

### 2. [옆집손주; 복지·법령 RAG·Agent](https://github.com/vosnuev/elderly-legal-rag)

- **성과**
  - MCP fake/live 계약 테스트 **28/28 통과**
  - 오답 **405건 → 8유형** 분류
  - 평균 used tokens **17.8% 감소**
- **목적**
  - 복지·법령 질문에 근거 기반 답변을 제공하는 Agentic RAG 서비스 구현
- **나의 역할**
  - 모델·provider 벤치마크 및 360문항 평가
  - LangSmith 기반 실행 단계 추적
  - 외부 MCP 도구 계약 테스트
- **사용 기술**
  - OpenRouter - 모델 3종 × provider 12개 조합을 같은 인터페이스로 바꿔 가며 비교하려고
  - LangSmith - 검색·도구·생성 단계별 호출을 추적해 어디서 틀렸는지 나누려고
  - FastMCP - 외부 도구(네이버·Firecrawl·TMAP)를 에이전트와 분리된 서버로 두고 같은 계약으로 테스트하려고
  - pytest - 같은 입력·출력 계약으로 fake·live 테스트를 나눠 돌리려고
  - ElevenLabs TTS - 답변을 음성으로 들려주는 합성 파이프라인을 만들려고

| 시행착오·문제 | 판단·고려한 점 | 해결 방법 |
| --- | --- | --- |
| - 검색·도구·생성 오류의 혼재<br>- 그럴듯한 답변만으로 실패 지점 확인이 어려운 문제 | - 점수 하나로는 어느 단계에서 틀렸는지 알 수 없음 | - 검색·도구·생성 단계별 추적<br>- 오답 405건을 8유형으로 분류 |
| - 개선 우선순위 판단 기준 부재 | - 상위 3유형(데이터 누락·근거 매핑·근거 없는 단정)이 **66.4%**<br>- 모델을 바꿔도 줄지 않는 유형이라고 판단 | - 모델 교체보다 검색·근거 연결 보강을 우선 |
| - 외부 도구 연동 계약의 검증 필요 | - 외부 API가 바뀌면 원인이 우리 코드인지 외부인지 구분이 안 됨 | - 동일 계약 기준의 fake/live 테스트 설계 (**28/28**, 단일 실행 기준) |

---

### 3. [고객 이탈 예측·CEO](https://github.com/vosnuev/CEO)

- **성과**
  - 개인 분석 실험 기준 **Recall 92.59%**
  - **ROC-AUC 0.9746**
  - 이커머스 리뷰 **388,918건** 확보
- **목적**
  - 이탈 예측을 고객 유지 의사결정 흐름으로 연결
- **나의 역할**
  - 공개 데이터 발굴
  - 개인 XGBoost 분석·튜닝
  - 임계값 민감도 및 Precision–Recall 검토
- **사용 기술**
  - XGBoost - 개인 실험에서 Recall 기준으로 가장 많이 이탈 고객을 잡아서
  - LightGBM - 같은 데이터로 비교할 후보 모델로
  - scikit-learn - Precision–Recall 곡선과 임계값별 결과를 비교하려고
  - pandas - EDA와 전처리를 위해

| 시행착오·문제 | 판단·고려한 점 | 해결 방법 |
| --- | --- | --- |
| - 기본 임계값 0.5에서 이탈 고객 미탐 증가 | - 놓친 이탈 고객은 되돌릴 수 없지만, 잘못 잡은 정상 고객은 쿠폰 한 장 값<br>- 미탐 비용이 더 크다고 판단 | - 미탐 비용 중심의 Precision-Recall 분석<br>- 의사결정 임계값 **0.32** 조정 |
| - 정확도만으로 운영 판단이 어려운 문제 | - 목적에 따라 봐야 할 지표가 다름 | - Recall·ROC-AUC의 목적별 분리 평가<br>- 임계값 변화에 따른 결과 비교 |
| - 팀 최종 제품에는 다른 모델이 채택됨 | - 제품이 이탈 확률을 합산해 기대 손실을 계산하는 구조<br>- 판정 정확도보다 확률 품질(Brier·Log Loss)이 중요 | - 채택되지 않은 이유를 README에 기록<br>- 모델은 제품이 출력을 쓰는 방식으로 골라야 한다는 기준 정리 |

---

### 4. [근태 업무 프로세스 개선; SchoolConnect Attendance](https://github.com/vosnuev/schoolconnect-attendance)

> **Attendance Process Improvement** - Unified attendance records that differed by manager into a single source of truth, and split the workflow into request, review and closing roles. Missed monthly closings fell from 80% to 5%.

[라이브 데모 · Live demo](https://schoolconnect-attendance.vercel.app/) (체험 계정 제공 · demo account available)

- **성과**
  - 월 마감 누락률 **80% → 5%**
  - 신청자 측(보호자) 직접 입력 **60%**
  - 다른 조직으로 확산
- **목적**
  - 담당자마다 따로 관리하던 근태 기록을 하나의 데이터 흐름으로 통합 (학교 출결 업무에 적용)
- **나의 역할**
  - 요구사항 정의 및 신청·확인·마감 단계별 역할(R&R) 설계
  - 데이터 모델 설계
  - React 기반 웹앱 제작·운영
- **사용 기술**
  - Base44 (초기 버전) - 반복 UI 구현보다 현장 요구사항과 데이터 흐름 정의에 집중하려고
  - Vercel Functions·Postgres (현재 버전) - 데이터 저장, 권한 검사, 로그인을 직접 관리하려고
  - 구글 설문·AppSheet - 첫 단계에서 빠르게 입력 흐름을 검증하려고 (데이터가 쌓이며 웹앱으로 이전)

| 시행착오·문제 | 판단·고려한 점 | 해결 방법 |
| --- | --- | --- |
| - 담당자별 기록 분산과 책임 불명확<br>- 월 마감 누락률 80% 문제 | - 안내 문구를 늘려도 입력 지점이 여럿이면 기록이 계속 어긋남 | - 신청·확인·마감 책임의 역할별 분리<br>- "신청자 입력 → 확인 담당자 확정 → 마감 담당자 마감" 단일 데이터 원천 |
| - 잘못된 근태 조합 입력 | - 자유 입력은 유효하지 않은 조합을 만듦 | - 근태 코드를 "유형 → 분류" 2단계로 제한 |
| - 신청자 측 1:1 카카오톡 자동 연락 불가 | - 카카오 API가 업체 채팅 방식이라 1:1 발송이 안 됨 | - 엑셀 메시지 자동 생성으로 대체 |

---

### 5. [OWM 판매 상담 RAG; K-뷰티 성분 가이드](https://github.com/vosnuev/owm-myeongdong-rag)

- **성과**
  - pytest **13개** · node:test **113개** 통과
  - 노션 제품 DB **1,444건** 전량 검색·분류 반영
  - 성분 미확인 **243건** 사유 문서화
- **목적**
  - 매장 직원이 손님의 피부 고민에 맞는 제품·성분·상담 멘트를 매장 자료 안에서 바로 찾는 상담 도구 구현
- **나의 역할**
  - 1인 개발: 데이터 수집·정제부터 검색·생성 엔진, 웹앱, 배포까지
  - 문자 bigram BM25 검색 및 Claude·Groq 생성 흐름 설계
  - 성분 가이드 웹앱 구현 및 Vercel 배포
- **사용 기술**
  - 문자 bigram BM25 - 띄어쓰기가 제각각인 한국어 제품·성분명을 형태소 분석기 없이 부분 일치로 찾으려고
  - Claude API(prompt caching) - 고민 세트와 판매 팁(약 24K자)을 매번 빠짐없이 넣으면서 반복 비용을 줄이려고
  - Groq Llama 3.3 - 무료로 쓰되, 하루 토큰 한도에 맞춰 질의별 상위 k개만 넣으려고
  - Notion API - 매장 제품 DB가 노션에 있어서
  - Vercel Serverless - 성분 가이드 웹앱을 별도 서버 없이 배포하려고

| 시행착오·문제 | 판단·고려한 점 | 해결 방법 |
| --- | --- | --- |
| - 자료에 없는 효능을 지어낼 위험 | - 화장품·의약품 상담에서 지어낸 효능은 그대로 손님에게 전달됨 | - "자료에 없으면 없다고 답하기"를 규칙 1순위로 설정<br>- 의약품·임신·복용약 질문은 약사 연결 |
| - 노션 공개 페이지가 JS로만 렌더링되어 본문 수집 불가 | - 일반 요청으로는 본문이 오지 않음 | - 노션 내부 API를 직접 호출하는 크롤러 구현 |
| - 무료 LLM의 하루 토큰 한도 | - 모델마다 비용 구조가 달라 같은 프롬프트 전략을 쓸 수 없음 | - Claude는 고민 세트 전체를 prompt cache로 제공<br>- Groq는 질의별 상위 k개 청크만 넣는 검색 방식으로 분리 |
| - 성분을 확인할 수 없는 제품의 분류 기준 부재 | - 추측으로 분류하면 잘못된 성분 안내로 이어짐 | - 추측 분류 금지, 공식 전성분으로 확인한 제품만 예외 등록<br>- 확인 못 한 제품은 사유와 함께 분리 |

---

### 6. [Trial Manager; 체험단 일정·동선 관리 웹앱](https://github.com/vosnuev/trial-manager)

- **성과**
  - Base44 프로토타입 → React·Supabase·Vercel **자체 호스팅 이전**
  - 기술 결정 기록(ADR) **9건**
- **목적**
  - 블로그 체험단 캠페인 등록, 마감·방문 일정, 방문 동선을 한 곳에서 관리
- **나의 역할**
  - 1인 개발: 노코드 프로토타입을 GitHub push 자동 배포 구조로 이전
  - 달력 일정·Kakao 지도 동선 기능 구현
  - Infisical 기반 비밀값 관리
- **사용 기술**
  - Supabase - DB·인증·스토리지가 한 번에 있고, 정형 데이터(캠페인·일정)를 SQL로 다루기 좋아서
  - Kakao Maps·Local API - 한국 주소·POI 정확도가 높고, 키 발급이 쉬워서
  - Vite + React - 이 앱은 SPA로 충분해 SSR이 필요 없고, 개발 빌드가 빨라서
  - TanStack Query - 서버 상태의 캐싱·재검증·재시도를 직접 만들지 않으려고
  - Vercel - GitHub push만으로 자동 배포되게 해서 외부 플랫폼 종속을 끊으려고
  - Infisical - `.env` 파일 없이 환경별 비밀값을 주입하고 배포 플랫폼과 동기화하려고

| 시행착오·문제 | 판단·고려한 점 | 해결 방법 |
| --- | --- | --- |
| - 배포 후 `/api` 요청이 SPA fallback에 걸려 함수 미호출 | - 함수 대신 index.html이 돌아옴 → 라우팅 규칙 순서 문제로 판단 | - rewrite 규칙에서 `/api` 경로 제외 |
| - 무료 지도(Leaflet)의 한국 장소 정보 부족 | - 방문 동선에는 건물명·역명 같은 한국 POI와 한국어 라벨이 필요 | - Kakao Maps로 교체 (결정 기록 남김) |
| - 캠페인 페이지 본문이 그려지기 전에 수집되어 빈 페이지 등록 | - 잘못된 데이터를 저장하는 것보다 등록하지 않는 편이 낫다고 판단 | - 본문 렌더링 대기, 이름 없는 페이지는 등록하지 않음 |
| - 리뷰 사진에 얼굴이 그대로 노출 | - 블로그에 공개될 사진이라 얼굴 보호가 필요하지만 원본도 남겨야 함 | - 업로드 시 얼굴 모자이크 선택, 원본 별도 보관 |
| - 지난 일정 노출·주말 계산 오프셋 오류 | - 지난 일정이 "다음 방문/마감"에 섞이고, 이번 주 토·일 계산이 한 칸씩 밀림<br>- 비동기 저장 누락도 함께 확인 | - 날짜 계산 및 저장 로직 수정 |

## 🧰 Skills

![AI & LLM](https://img.shields.io/badge/AI_%26_LLM-0F766E?style=for-the-badge&logo=openai&logoColor=white) RAG · LangChain · LangGraph · Agent Workflow · Qdrant  
![Backend](https://img.shields.io/badge/BACKEND-1E3A5F?style=for-the-badge&logo=fastapi&logoColor=white) Python · FastAPI · Django · REST API · PostgreSQL  
![Data & ML](https://img.shields.io/badge/DATA_%26_ML-D97706?style=for-the-badge&logo=python&logoColor=white) Pandas · scikit-learn · XGBoost · Model Evaluation  
![Service](https://img.shields.io/badge/SERVICE-7C3AED?style=for-the-badge&logo=react&logoColor=white) React · API Contract · Testing · Git

## 🔗 Other Projects

[Search Park](https://github.com/vosnuev/Search-Park) ·
[Curriculum Agent](https://github.com/vosnuev/curriculum_agent) ·
[Shopping Assistant](https://github.com/vosnuev/Shopping_app) ·
[Subway Crowd Check](https://github.com/vosnuev/Subway_CrowdCheck) ·
[MCP Study](https://github.com/vosnuev/MCP_study) ·
[Notice Bot](https://github.com/vosnuev/notice) ·
[Score Prediction](https://github.com/vosnuev/score-prediction-analysis) ·
[TOEIC Flashcards](https://github.com/vosnuev/toeic-flashcards) ·
[Note App](https://github.com/vosnuev/Noteapp)

## How I Build

```text
문제·실패 조건 정의 → 데이터 흐름과 API 계약 설계 → 구현 → 테스트·평가 → 오류 유형화 → 다음 개선 기준 설정
```

> 모델을 연결하는 데서 멈추지 않고, 결과가 왜 맞고 어디서 실패하는지 설명할 수 있는 AI 서비스를 만듭니다.
