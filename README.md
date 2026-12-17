# yhj25

학습 계획 관리 웹서비스와 정적 포트폴리오 사이트를 직접 설계·구현·배포하며 기록하는 공간입니다.

- **GitHub:** https://github.com/yhj25
- **포트폴리오 웹사이트:** https://yhj25.github.io/MyWebPage/

## 기술 스택
- **Frontend:** Vue 3, TypeScript, Vite, Hugo
- **Backend / Infra:** Firebase (Authentication, Cloud Firestore), JCloud (Ubuntu, Nginx)
- **Tools / CI:** Git, GitHub Actions, GitHub Pages

---

## 주요 프로젝트

### 1. 학습 계획 관리 웹서비스 (`mysite`)
- **소개:** 일간·주간·장기 학습 계획을 계정별로 분리해 관리하고, 달성률 계산과 상태 전이·일정 경고를 제공하는 웹 애플리케이션입니다.
- **주요 기능:**
  - Firebase Authentication 기반 회원가입·로그인·로그아웃 및 비로그인 접근 가드
  - 학습 계획 CRUD(등록·조회·수정·삭제) 및 일간·주간·월간 기간별 필터링
  - 완료 항목 직접 수정 제한(State 패턴), 일정 중복·과부하 경고, 마감일 과거 날짜 차단
  - Observer 패턴 기반 달성률 요약 및 개수 기준 달성률 표시 (시간 기준 전략 코드·테스트 구현 포함)
  - Singleton, Factory Method, Builder, Strategy, State, Observer, Repository/Adapter, Decorator 총 8종 디자인 패턴 적용
- **사용 기술:** Vue 3, TypeScript, Vite, Firebase (Auth · Firestore), GitHub Actions, JCloud (Ubuntu · Nginx 1.24.0)
- **본인 역할 및 기여 (개인 프로젝트 · 100%):**
  - 기획, 데이터 구조(`users/{ownerId}/plans/{planId}`) 설계, 패턴 8종 구현, UI 제작, JCloud 배포 및 테스트 전 과정 수행
  - Issue 8건(`#1, #3, #5, #6, #9, #10, #12, #14`) · PR 8건(`#2, #4, #7, #8, #11, #13, #15, #16`) 단위 브랜치 개발, 커밋 67개
  - 주요 트러블슈팅: 계획 수정 시 중복 생성 오류 해결(PR `#11`), HTTP 배포 환경 `crypto.randomUUID()` 호환성 폴백 처리, 폼 초안 상태 동기화 디버깅
  - **배포 주소:** http://113.198.66.75:24163
- **코드 주소 및 실행 방법:**
  - **저장소:** https://github.com/yhj25/mysite
  ```bash
  git clone [https://github.com/yhj25/mysite.git]
  cd mysite
  npm install
  # .env.example을 복사해 .env.local 생성 후 Firebase 웹 앱 설정값 4개 입력
  # (VITE_FIREBASE_API_KEY, VITE_FIREBASE_AUTH_DOMAIN, VITE_FIREBASE_PROJECT_ID, VITE_FIREBASE_APP_ID)
  npm run dev      # 로컬 개발 서버 실행
  npm run build    # 프로덕션 빌드 (dist/ 생성)
  npm run preview  # 빌드 결과물 미리보기

----------------------------------------------------------

개인 포트폴리오 웹사이트 (MyWebPage)
소개: Hugo 정적 사이트 제너레이터와 GitHub Actions 자동 배포를 활용해 구축한 개인 포트폴리오 사이트입니다.

주요 기능 및 개선 내용:
테마 기본 일본어(ja) 설정을 한국어(ko) 및 콘텐츠 경로(site/content/ko/)로 전환
원본 데모 문구 정리 및 본인 관심 분야·학습 목표 작성
사이드바에 GitHub 프로필 및 실습 앱(Mini-Todo) 배포 링크 연동
반응형 레이아웃(1440px / 390px) 및 키보드 접근성(Tab / Enter) 검증

사용 기술: Hugo (Extended v0.120.0+), Git, GitHub Actions, GitHub Pages

본인 역할 및 기여 (개인 프로젝트 · 100%): 테마 환경 설정, 콘텐츠 한국어화, 경로 오류 해결, 자동 배포 파이프라인 및 기능 검증표 작성

배포 주소: https://yhj25.github.io/MyWebPage/
저장소: https://github.com/yhj25/MyWebPage

----------------------------------------------

실습 프로젝트

Singleton 패턴 구현 (TypeScript): private constructor()와 정적 getInstance()로 단일 인스턴스 및 상태 공유를 검증한 실습 (npm install → npx tsx main.ts) · 저장소: https://github.com/yhj25/singleton

Mini-Todo: React · Vite · Firebase SDK 기반 할 일 목록 실습 · 배포 주소: https://yhj25.github.io/mini-todo/

  
