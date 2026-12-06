# 데이터 인텔리전스 부트캠프 — 프로젝트·과제 포트폴리오

데이터로 문제를 정의하고, 통계로 검증하고, 의사결정에 쓸 수 있는 형태(보고서·대시보드)로 전달한 작업을 모은 저장소입니다.

## 대표 프로젝트

| 프로젝트 | 질문 | 핵심 결과 | 결과물 |
|---|---|---|---|
| [민원 분야 자동 분류와 숨은 데이터 누수](https://github.com/yub-2n/minwon-intent)<br>개인 프로젝트 · 별도 저장소 | 시청 민원을 18개 분야로 자동 분류할 수 있을까? 공식 점수는 믿을 만할까? | AI Hub 공식 검증셋 누수(점수 **+15~37%p** 부풀림)를 찾아 원문 단위로 다시 채점 → RoBERTa 미세조정 Macro-F1 **0.684**, 민원 54%를 정확도 95.6%로 자동 분류 | [README·코드](https://github.com/yub-2n/minwon-intent) |
| [약관 난이도와 보험금 분쟁 결과](projects/04_insurance-cx-terms-difficulty/)<br>보험 CX · 3인 팀 | 어떤 약관 조항부터 쉽게 고쳐 쓸까? | 분쟁의 46%가 '보험금 지급사유' 조항에 집중, 난이도와 결과의 연관은 불확실 → 해당 조항부터 시험 개선 권고 | [▶ 대시보드](https://yub-2n.github.io/ai-data-bootcamp/projects/04_insurance-cx-terms-difficulty/dashboard/) |
| [비 한 번에 놓치는 외지인 매출](projects/05_bigcontest-climate-commerce/)<br>빅콘테스트 · 3인 팀 | 큰비가 오면 관광 상권 매출은 얼마나 줄고, 다시 돌아올까? | 30mm 호우일 춘천 외지인 결제 **−21.5%**, 5일 뒤에도 하루치의 48.3% 미회복(비 한 번에 약 7억 원, 최소 추정) → 30mm 날씨지수 보험 제안 | [보고서 PDF](projects/05_bigcontest-climate-commerce/bigcontest_final_report.pdf)·코드 |
| [궁·능 관람객 예측과 인력 배치](projects/03_timeseries-forecast-report/)<br>시계열 · 4인 팀 | 관람객을 예측해 인력 배치 비용을 줄일 수 있을까? | Chronos-2 + 운영 정보로 인력 배치 비용 **−42.8%** (백테스트) | [보고서](projects/03_timeseries-forecast-report/timeseries_report_summary.pdf)·[발표 자료](projects/03_timeseries-forecast-report/timeseries_final_presentation.pdf) |
| [Olist 셀러 유치 전략](projects/02_olist-seller-acquisition-dashboard/)<br>대시보드 · 4인 팀 | 어떤 셀러를 유치해야 실제 판매로 이어질까? | 유통×중대형 온라인 셀러 활성화율 54.9% (평균 44.1%) → 같은 계약으로 활성 셀러 **+24.6%** | [▶ 대시보드](https://yub-2n.github.io/ai-data-bootcamp/projects/02_olist-seller-acquisition-dashboard/step7_dashboard.html) |
| [Olist 배송 지연과 리뷰](projects/01_olist-delivery-review/)<br>ML · 4인 팀 | 배송 지연은 리뷰를 얼마나 깎고, 어디서 생길까? | 지연 시 평균 리뷰 4.29 → **2.57점**, 지연의 81%가 운송사 구간 → 정시율·운송사 관리 권고 | 분석 노트북·발표 자료 |

## 개인 과제 하이라이트

- [할인 정책 수익성 대시보드](대시보드/) (Superstore) — 할인 20% 초과 구간에서 이익이 적자로 뒤집히는 지점을 찾아 **할인 상한 20%**를 권고 · [▶ 대시보드](https://yub-2n.github.io/ai-data-bootcamp/%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C/superstore_discount_dashboard.html)
- [Amazon 판매 데이터 기반 추천 시스템 설계](amazon_task/) (SQL) — 상품 1,465건으로 관점이 다른 추천 로직 5종 설계
- [A/B 테스트 종합 과제](D017_ABtest/) — 랜딩 페이지 전환율: SRM 점검 → 카이제곱 검정 → 검정력·MDE → 의사결정

## 사용 기술

- Python, Jupyter Notebook
- 데이터 처리: pandas, NumPy, Polars
- 시각화: matplotlib, seaborn, Plotly, missingno
- 웹 스크래핑: requests, BeautifulSoup, Selenium
- 통계: SciPy, statsmodels
- 머신러닝: scikit-learn, XGBoost
- SQL (amazon_task)

## 폴더 구조

```
ai-data-bootcamp/
├── projects/        팀 프로젝트 5개 (ML, 대시보드, 시계열, 보험 CX, 빅콘테스트)
├── D001 ~ D021/     주차별 과제 노트북 (D017은 D017_ABtest/)
├── 대시보드/         할인 정책 수익성 진단 대시보드 (개인 과제)
├── amazon_task/     Amazon 판매 데이터 기반 추천 시스템 설계 (SQL)
├── index.html       대시보드 모음 (GitHub Pages 첫 화면)
├── .gitignore
└── README.md
```

## 올리는 것과 올리지 않는 것

- 데이터셋(CSV·XLSX·ZIP)은 원칙적으로 저장소에 올리지 않습니다 (.gitignore). 예외로 amazon_task/에는 과제 결과 CSV가 포함되어 있습니다.
- 강의 제공 자료(이론 노트북 등)는 올리지 않습니다.
- D006 노트북은 d006_work/orders_raw.csv(주문 원본 데이터)를 읽어서 orders_clean.csv를 만듭니다. 이 두 파일은 저장소에 올리지 않았으니, 실행하려면 원본 파일을 D006/d006_work/ 폴더에 넣어 주세요.

<a name="주차별-과제"></a>

## 영역별로 배운 것과 과제

아이펠 데이터 인텔리전스 과정에서 배운 영역별로 정리했습니다. 앞쪽 영역은 주차별 과제 노트북(D001~D021), 뒤쪽 영역은 팀 프로젝트로 연결됩니다.

| 영역 | 배운 것 | 과제·프로젝트 |
|---|---|---|
| 데이터 다루기 | pandas 정제·병합·집계, 로그 파싱, 전처리 파이프라인, 대용량 처리(Polars), 데이터 품질 진단 | [D002](D002/) 따릉이 EDA · [D003](D003/) 데이터 정제 · [D004](D004/) 병합·집계 · [D005](D005/) 웹 로그 · [D006](D006/) 전처리 파이프라인 · [D007](D007/) 대용량 처리 · [D009](D009/) 품질 진단·EDA |
| 웹 스크래핑 | requests, BeautifulSoup, Selenium, 크롤링 윤리 | [D010](D010/) 스크래핑 입문 · [D011](D011/) 동남아 날씨 비교 |
| 시각화·대시보드 | matplotlib·seaborn·Plotly, 검증·탐색·전달용 시각화, 대시보드 설계 | [D008](D008/) 시각화 보고서 · [할인 정책 대시보드](대시보드/) · [Olist 셀러 유치 대시보드](projects/02_olist-seller-acquisition-dashboard/) |
| SQL | 조회부터 CTE·윈도우 함수, 서비스 지표(AARRR·퍼널·코호트) | [Amazon 추천 시스템 설계](amazon_task/) |
| 통계 | 기술·추론통계, 신뢰구간, 가설검정, 상관과 회귀, 인과와 상관, A/B 테스트 | [D012](D012/) ~ [D016](D016/) · [D017 A/B 테스트 종합 과제](D017_ABtest/) |
| 머신러닝 | 선형·로지스틱 회귀, 의사결정나무·앙상블, 교차검증, 분류 지표·불균형, 피처 엔지니어링·누수, 군집화·차원축소, SHAP | [D018](D018/) ~ [D021](D021/) · [Olist 배송 지연과 리뷰](projects/01_olist-delivery-review/) |
| 심화통계 | 우도·MLE, 베이즈, 부분 풀링, GLM, MCMC, 부트스트랩 구간 | [궁·능 예측](projects/03_timeseries-forecast-report/) (부트스트랩 구간) · [보험 CX](projects/04_insurance-cx-terms-difficulty/) (로지스틱·Firth 회귀) |
| 시계열 | 분해·ARIMA·SARIMA, 예측 정확도 평가, 글로벌 모델·Chronos-2·공변량·분위수 예측 | [궁·능 관람객 예측과 인력 배치](projects/03_timeseries-forecast-report/) |
| 자연어처리 | 형태소 분석, TF-IDF, 문장 임베딩, 토픽 모델링(BERTopic·LDA), LLM 라벨링과 골드 표본 검증 | [약관 난이도와 보험금 분쟁 결과](projects/04_insurance-cx-terms-difficulty/) |
