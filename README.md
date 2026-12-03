# 성격 차이 이해 & 존중 미니게임

GitHub Pages 정적 웹사이트 + Supabase Auth/Postgres를 사용하는 학급용 미니게임입니다.

## 파일 구성
- `index.html`: 학생용 퀴즈 참여 및 답변 제출 페이지
- `teacher.html`: 교사용 로그인 및 분석 대시보드
- `supabase-config.js`: Supabase 프로젝트 URL, publishable/anon key, 학급 코드 설정
- `supabase-schema.sql`: 테이블, 인덱스, RLS 정책 생성 SQL
- `.github/workflows/pages.yml`: main 브랜치 push 시 GitHub Pages 자동 배포
- `설치_배포_안내서.md`: Supabase 설정, 교사 계정 등록, GitHub 배포 순서

## 빠른 시작
1. Supabase 프로젝트를 만든 뒤 SQL Editor에서 `supabase-schema.sql` 전체 실행
2. Supabase Authentication에서 Anonymous sign-ins를 활성화
3. `supabase-config.js`에 Project URL과 Publishable key(또는 legacy anon key) 입력
4. Authentication > Users에서 교사 이메일 계정을 생성하고, 안내서의 SQL로 `respect_teacher_profiles`에 등록
5. 파일 전체를 GitHub 저장소의 `main` 브랜치 루트에 업로드
6. 저장소 Settings > Pages에서 Source를 GitHub Actions로 설정
7. 배포 주소의 `/index.html`을 학생에게, `/teacher.html`을 교사에게 안내

## 보안
브라우저에는 Supabase Publishable/anon key만 둡니다. `service_role` 또는 Secret key를 절대 업로드하지 마세요. 학생은 익명 인증으로 본인 응답만 제출·조회할 수 있고, 교사 전체 조회는 `respect_teacher_profiles` 등록 여부를 RLS 정책에서 검사합니다. 학생 닉네임은 개인 식별 정보가 아닌 수업용 별칭을 사용하세요.
