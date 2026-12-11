# 📅 우리 언제 만나? (친구 일정 맞추기)

주소: https://ujnuy.github.io/schedule/

## 사용법
1. **호스트**: 모임 이름, 날짜 범위, 인원 수, 참여자 이름을 정하고 "방 만들기" → 링크를 단톡방에 공유
2. **친구들**: 링크 접속 → 본인 이름 선택 → 되는 날짜를 눌러서 선택 → 저장
3. **결과 보기**: 모두 되는 날짜 목록 + 한 명만 빠지는 날 목록이 자동으로 계산돼요 (실시간 갱신)

## 공용 저장소(Firebase) 연결하기 — 한 번만, 약 5분
GitHub Pages는 파일만 보여주는 곳이라 친구들 입력을 모아둘 저장소가 따로 필요해요.
연결 전에는 "테스트 모드"(내 브라우저에만 저장)로 동작합니다.

1. https://console.firebase.google.com 접속 → **프로젝트 추가** (Google Analytics는 꺼도 됨)
2. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: `asia-southeast1(싱가포르)` 추천 → **잠금 모드**로 시작
3. Realtime Database의 **규칙** 탭에 아래를 붙여넣고 **게시**
   ```json
   {
     "rules": {
       ".read": false,
       ".write": false,
       "rooms": {
         "$room": {
           ".read": true,
           ".write": "!data.exists()",
           "avail": {
             "$i": { ".write": true }
           }
         }
       }
     }
   }
   ```
   (방은 새로 만들 때만 쓸 수 있고, 이후엔 각자 날짜만 수정 가능. 방 목록 전체 조회는 불가)
4. **프로젝트 설정(⚙️) → 일반 → 내 앱 → 웹(</>)** 으로 앱 등록 → 나오는 `firebaseConfig` 값을 복사
5. `schedule/config.js`의 `window.FIREBASE_CONFIG = null;` 을 복사한 값으로 바꾸기
   (`databaseURL` 이 꼭 들어있어야 해요. 없으면 Realtime Database 화면 상단의 주소를 넣어주세요.)
6. 커밋 & 푸시하면 1~2분 뒤 반영 끝!

> Firebase 웹 설정값(apiKey 등)은 원래 공개되는 값이라 GitHub에 올려도 괜찮아요. 보안은 위 규칙이 담당합니다.
