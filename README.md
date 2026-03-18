## 👋🏻 Introduce
백엔드 개발자를 목표로 공부하고 있는 원다빈입니다.  
사용자 경험을 고려한 서버 설계에 관심이 있으며, 
AI 기반 기능을 활용한 서비스 개발을 통해 데이터 구조 설계와 API 구현 경험을 쌓고 있습니다.

---

## 🛠 Tech Stack
### 🧠 Language
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
### ⚙️ Backend
![Spring Boot](https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/JPA-59666C?style=for-the-badge)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=for-the-badge)
![Spring Security](https://img.shields.io/badge/SpringSecurity-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
### 🗄 Database
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
### 🎨 Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Zustand](https://img.shields.io/badge/Zustand-000000?style=for-the-badge)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
### ☁️ DevOps / Infra
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
### 🔧 Tools & Collaboration
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
### 🤖 AI / API
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-000000?style=for-the-badge)
![YouTube API](https://img.shields.io/badge/YouTube_Data_API-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

---

## 🚀 Projects
### ☁️ NUBO - 자기개발형 숏폼 소비자를 위한 AI 기반 지식 저장소
- 🔗 https://github.com/2025SWU-Nubo/nubo-backend
#### 💡 주요 기능
- YouTube shorts, Instagram Reels 영상 기반 내용 요약 카드 생성
  - Whisper 기반 음성 → 텍스트 변환 및 GPT 기반 요약/태그 생성
- 영상 카테고리 자동 분류 및 그룹화
- 성장 보드를 통한 지속적 학습 동기 부여
- 사용자 관심사 기반 새로운 영상 추천
#### 🛠 담당 역할
- Spring Boot 기반 백엔드 API 설계 및 구현
- 영상 처리 파이프라인 (yt-dlp → Whisper → GPT) 흐름 구성
- 카드 / 보드 / 섹션 도메인 구조 설계
- 성장 보드(카드 열람 기반) 표현 로직 구현
- 사용자 관심사 기반 새 Youtube 영상 추천 알고리즘 구현
#### ⚙️ Tech Stack
- Spring Boot, JPA, MySQL, Google OAuth, OpenAI API, Whisper

### 📖 Booksy - 종이책 독서를 이어가게 만드는 작은 습관 도우미
- 🔗 https://github.com/2025SWU-Booksy/booksy-backend
#### 💡 주요 기능
- 사용자 정보 기반 도서 추천 및 독서 스케줄 생성
- 타 앱 이동을 차단하는 독서 타이머
- 도서 정보 통합 제공 (오프라인 서점 및 도서관 위치)
- 기간별 독서 리포트, 회원 랭킹, 배지
#### 🛠 담당 역할
- 프로젝트 리딩 및 협업 환경 관리
- Spring Boot 기반 백엔드 API 설계 및 구현
- 도메인 중심 설계 (Book, Plan, Category, Notification, Search, AI)
- 전역 예외 처리(Global Exception Handling) 구조 구현
- OpenAI API 기반 독서 보조 기능 개발
#### ⚙️ Tech Stack
- Spring Boot, JPA, MySQL, JWT, OpenAI API

### 🎧 ChillVibe - 음악 취향 소통 커뮤니티
- 사용자가 자신의 음악적 취향을 다양하게 표현하고, 커뮤니티와 소통할 수 있는 웹 서비스
- 🔗 https://github.com/TEAM-ChillVibe/chillvibe-backend
- 🔗 https://github.com/TEAM-ChillVibe/chillvibe-frontend
- 사용 기술: Spring Boot, MySQL, Spotify API
- 담당 역할:
  - 프론트엔드 UI 디자인 및 공통 컴포넌트 구조 설계
  - 재사용 가능한 컴포넌트 기반 UI 구현
  - 특정 도메인 백엔드 API 개발

### 🐢 Gobooks - 천천히, 꾸준히 읽는 즐거움을 강조하는 인터넷 책 쇼핑몰
- 독자들에게 책을 구매하고 끝까지 읽어낼 수 있다는 희망을 전하는 웹 서비스
- 🔗 https://github.com/GobooksShop/gobooks-backend
- 🔗 https://github.com/GobooksShop/gobooks-frontend
- 사용 기술: Spring Boot, MySQL, QueryDsl
- 담당 역할:
  - 프론트엔드 UI 디자인 및 공통 컴포넌트 구조 설계
  - 재사용 가능한 컴포넌트 기반 UI 구현
  - 특정 도메인 백엔드 API 개발
