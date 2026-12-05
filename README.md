### 안녕하세요, westco2입니다

Java · Spring으로 백엔드를 만들고, **로컬 LLM**을 붙여 집에서 매일 쓰는 서비스를 직접 운영합니다.
데이터를 모으고 다듬는 배치부터 화면, 배포 · 모니터링까지 한 사람이 끝까지 만드는 걸 좋아합니다.

<p>
  <img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Spring_Batch-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Batch">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
</p>

---

### 대표 프로젝트

#### [오늘 뭐 볼까?](https://github.com/westco2/ott-curator) · OTT 작품 통합 · 리뷰 AI 분석 · 취향 추천

<a href="https://github.com/westco2/ott-curator"><img src="https://raw.githubusercontent.com/westco2/ott-curator/main/docs/screenshots/home.png" width="720" alt="오늘 뭐 볼까? 홈 화면"></a>

국내 OTT 8곳의 작품 **3.5만 편**을 한 곳에서 찾고, 사용자 리뷰 **1.7만 개**를 로컬 LLM으로 분석한 여론과 내 좋아요로 "오늘 볼 작품"을 골라 주는 사이트.
맥미니 한 대에서 수집 배치 · API · LLM · DB를 모두 돌리고, 가족이 휴대폰 앱(PWA)처럼 매일 씁니다.

- **서버 두 개, DB로만 대화**: 늘 켜진 웹 서버(api)와 새벽에만 켜졌다 꺼지는 작업 서버(batch)를 Gradle 멀티모듈로 분리. 잡 요청 큐 · Postgres NOTIFY로 연결
- **API 비용 없는 리뷰 분석**: 로컬 Gemma가 묶어서 분류하고, 확신이 낮은 리뷰만 다른 계열 모델(Qwen)이 재판정
- **믿을 수 있는 평점**: 투표 수 보정(Bayesian) + 백분위로 "드라마 중 상위 12%"
- **추천 이유가 보이는 추천**: 임베딩(pgvector) 근접 + 취향 · 품질 · 신선도 점수, MMR로 다양하게
- **LLM 태깅 · 계절 큐레이션**: 정해진 태그 사전 안에서만 고르게 해 한국 작품의 빈 태그를 채우고, 크리스마스 · 명절 · 수능 같은 시기별 줄을 자동으로
- **테스트 · 운영**: Testcontainers(실제 Postgres) 백엔드 테스트 120개, Playwright e2e(PC · 모바일), GitHub Actions, launchd 상시 운영 · 텔레그램 알림

`Java 21` `Spring Boot 4` `Spring Batch 6` `PostgreSQL 17 + pgvector` `React 19` `Ollama` `Claude API`

---

### 이전 프로젝트 (학원 팀 프로젝트, 2024)

| 프로젝트 | 내용 | 맡은 일 | 기술 |
|---|---|---|---|
| [Groups](https://github.com/westco2/Groups) | 코딩 학습 관리 솔루션: 학습 그룹 · 숙제(코딩 테스트) · 질문 게시판 · 결제 | 조장 · 그룹 / 숙제 / 마이페이지 · 통합 · AWS 배포 | Spring Boot · MyBatis · JPA · MySQL |
| [Medics](https://github.com/westco2/Medics) | 대학 학사정보시스템의 보건 서비스: 진료 · 의약품 / 질병코드 · 대여 | 조장 · 진료 프로세스 · 의약품 관리 · UX/UI · 통합 | Spring Boot · MyBatis · JPA · MySQL |
| [APPLE](https://github.com/westco2/APPLE) · [Aphone](https://github.com/westco2/Aphone) | 애플 UI를 클론한 아이폰 중고 거래 사이트 (입찰 · 시세) | 조장 · 메인 / 상품 상세 / 입찰 / 결제 | HTML · CSS · JS → Spring Boot |
