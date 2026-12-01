# 아쿠아 비서실 · 피클 통합 HQ

**12-Phone HQ (총괄 2 + 직원 최대 10)** 확장형 워크룸 대시보드. 2026-12-02 기준 **11/12 연결 · 전원 가동 중**(미등록 1 슬롯). **단일 HTML 파일**이라 어디서든 바로 열립니다.
이 폰(@choihyeogjae5) 4채널 · 2작품 + 메인폰(@choihyeogjae6) 9계정 · 3작품 + 직원 폰 9대 채널 운영 = **플랫폼 10종 · 계정 52 · 작품 9편** (2026-12-02 기준).
(이미지·아이콘 모두 base64로 파일 안에 박혀 있어 같이 올릴 파일이 없습니다.)

| 파일 | 설명 |
|---|---|
| `aqua-office.html` | 대시보드 본체 (이미지·아이콘 임베드 완료) |
| `aqua-office-room.png` | 아이소메트릭 비서실 원본 (1329×1183, 투명 배경) |
| `aqua-office-room-original.png` | 생성 원본 (검은 배경 버전 백업) |
| `room_880.webp` | HTML에 심은 리사이즈본 (880×783, 102KB) |
| `aqua-office-icon.png` | 홈 화면 추가용 라일락 아이콘 180×180 |

## 여는 법

- **iPhone**: 파일 앱에서 `aqua-office.html` → 공유 → Safari로 열기 → 공유 → "홈 화면에 추가"
  (PWA 메타태그가 들어 있어 앱처럼 전체화면으로 뜨고, 아이콘 이름은 `피클 HQ`)
- **Netlify Drop / GitHub Pages**: `aqua-office.html` 한 개만 업로드하면 됩니다. `index.html`로 이름을 바꾸면 루트에서 바로 열립니다.

## 조직 체계 (12-Phone HQ)

| 구분 | 슬롯 | 연결 폰 | 역할 |
|---|---|---|---|
| 총괄 | 2 | `@choihyeogjae5` · `@choihyeogjae6` | 비서총괄(Chief of Staff) · 기획총괄(Chief Planning Lead) |
| 직원 | #01 | `@sinyeong4` (보들이) | 집필 — 샤오홍슈·X맛집·몽골페북·문명전쟁·글로벌 |
| 직원 | #02 | `@laikis5` | 해외 번역 — 영문 60편 |
| 직원 | #03 | `@ledis7` | 집필 — 겜판·광개토 원고, 뷰티 3채널·문명전쟁 릴스 |
| 직원 | #04 | `@lailla5` | 집필 — 로판·악녀·칭기즈칸 릴스, 뷰티 3채널 |
| 직원 | #05 | `@lyui5` | 영문·웹소설 — 엔젤테이머, 샤오홍슈·Threads·몽골 페북 |
| 직원 | #06 | `@finelee9` | 검수·리서치 — X·페이스북·샤오홍슈·Threads |
| 직원 | #07 | `@lyui7` | 집필 — 칭기즈칸·조선 in time, X·Threads·샤오홍슈·레딧 |
| 직원 | #08 | `@piting28` | 숏폼·바이럴 — 틱톡·Threads·샤오홍슈·블로그 감시 |
| 직원 | #09 | `@piting17` | 채널 운영 — 연결·가동 중 |
| 직원 | #10 | 미등록 | 12번째 폰 슬롯 |

## 매일 업데이트하는 법

파일 안의 `<script id="office-data" type="application/json">` 블록 **하나만** 교체하면 화면 전체가 갱신됩니다.
나머지 HTML/JS는 손대지 않습니다.

```jsonc
{
  "meta":     { "date": "2026-12-02 수", "fullDate": "2026-12-02", "updatedAt": "08:40" },
  "weather":  { "summary": "맑음 2~11℃", "air": "초미세먼지 보통" },
  "nextUp":   { "time": "09:30", "title": "X 게시물 발행 · EN-20", "note": "...", "view": "channels" },

  // 12-Phone HQ 팀 — 총괄 2(group:"exec") + 직원 10(group:"staff").
  // 폰별 상태 보고가 오면 해당 멤버만 고치면 됩니다.
  // status: active(가동 중) / linked(연결 완료) / wait(대기 중) / pending(슬롯 대기)
  "team": [
    { "id": "aqua", "name": "아쿠아", "handle": "@choihyeogjae5", "initials": "ㅇ",
      "color": "#9C81DB", "role": "비서총괄 (Chief of Staff)", "group": "exec", "device": "이 폰",
      "duty": "비서실 총괄 — 12-Phone HQ(총괄 2 + 직원 10) 지휘·보고",
      "progress": "오늘 자동 스케줄 10건 대기",
      "status": "active", "statusText": "가동 중" },
    { "id": "slot05", "slot": "Staff #05", "name": "Staff #05", "handle": "미배정", "initials": "05",
      "color": "#B7A48C", "role": "SNS·숏폼", "group": "staff", "device": "슬롯 05",
      "duty": "직무 예시 — SNS·숏폼",
      "progress": "새 폰 연결 시 team의 slot05 객체만 채우면 즉시 편입",
      "status": "pending", "statusText": "슬롯 대기" }
  ],

  // 팀 간 소통 로그 — 최신 항목을 위에.
  "comms": [
    { "time": "오늘 08:40", "from": "아쿠아", "to": "보들이", "kind": "수령", "ok": true,
      "text": "《문명전쟁》 65~80화 16편 Drive 업로드 확인" }
  ],

  // 방 안 4개 구역(웹소설 연재실 / SNS·해외 채널 / 오늘 일정 / 모니터)
  "rooms": [
    { "id": "novel", "icon": "📚", "name": "웹소설 연재실", "where": "책장",
      "badge": "6개 채널 · 오늘 19:00",
      "hot": { "x": 2.5, "y": 9, "w": 32, "h": 63, "pinX": 18, "pinY": 66 },
      "groups": [ /* { title, tag, rows:[{ nm, mt, kv, st:["ok","연재중"] }] }
                      { divider: "메인폰 · 최○○ (@choihyeogjae6) — 웹소설 3작품" } ← 폰 구분선 */ ] },
    { "id": "channels", "icon": "📱", ... },   // groups
    { "id": "schedule", "icon": "📅", "timeline": [ {"time":"09:30","ch":"X","it":"..."} ],
      "todos": [ { "id": "mzfit-token", "tx": "...", "note": "오늘 마감" } ] },
    { "id": "monitor", "icon": "📬", "stats": [ {"k":"와이프레임","v":"7<small>/7</small>"} ],
      "backoffice": [ { "nm":"GitHub 트렌드 브리핑", "mt":"매일 09:30", "kv":"09:30", "st":["ok","가동"] } ],
      "notes": [ { "lv": "warn", "icon": "⚠️", "t": "제목", "x": "설명" } ] }
  ]
}
```

- `hot` 좌표는 방 이미지 기준 **%** (`x,y,w,h` = 클릭 영역, `pinX,pinY` = 라벨 위치). 방 이미지를 바꾸지 않으면 그대로 두면 됩니다.
- `st` 상태 배지 색: `ok`(초록) · `wait`(주황) · `warn`(빨강) · `info`(라일락).
- `groups` 항목에 `title` 대신 `divider`를 넣으면 폰별 구분선으로 표시됩니다(소설·채널 탭 공통).
- `monitor.backoffice`는 메인폰 백오피스 자동화 목록(`nm`·`mt`·`kv`·`st`), `monitor.stats`·`notes`는 이 폰 자동화·알림입니다.
- 체크박스(직접 할 일)는 `localStorage`(`aqua-office-todos-v1`, 키는 `날짜#id`)에 저장되고, 파일로 열어 저장이 막히면 메모리 폴백으로 같은 세션 동안은 유지됩니다. `fullDate`를 바꾸면 새 날짜로 초기화됩니다.

## 새 폰을 슬롯에 편입하는 법

1. `team` 배열에서 빈 슬롯(`"id": "slot05"` ~ `"slot10"`) 하나를 고릅니다. 슬롯이 모자라면 `slot11` 식으로 같은 형태를 추가하면 됩니다.
2. 그 객체의 `name`·`handle`·`initials`·`color`·`role`·`device`·`duty`·`progress`를 새 폰 정보로 채웁니다.
3. `status`를 `pending` → `active`(또는 `linked`)로, `statusText`를 `미등록 (12번째 폰 대기)` → `연결됨 · 가동 중`으로 바꿉니다.
4. 헤더 칩·홈 팀 카드·팀 탭의 `n/12 연결 · 가동 중 (미등록 n)` 수치는 자동으로 다시 계산됩니다. 별도 숫자 수정은 필요 없습니다.

## 구조

- 상단: 제목/날짜/업데이트 시각 + 팀 연결 칩(`12-Phone HQ · 11/12 연결 · 가동 중`) + 서울 날씨·미세먼지 칩
- 홈: 아이소메트릭 방(클릭 4구역) → 요약 배지 4개 → **👥 12-Phone HQ 팀 카드**(총괄 2 / 직원 10 · 슬롯 6 대기) → 다음 일정 → 확인할 것
- 탭: 홈 / 팀 / 소설 / 채널 / 할 일 (모니터는 책상 핫스팟·"모니터 전체 ›"로 진입)
- 팀 탭: 연결 상태 게이지(11/12 · 92%) → **총괄 2대(지휘부)** → **직원 10대(연결·가동 9 · 미등록 1)** → 💬 팀 간 소통·협업 로그
- 소설 탭: 폰별 구분선(이 폰 / 메인폰 / 보들이 폰) 아래 작품 그룹 · 채널 탭: 폰별 17개 채널
- 할 일 탭: 전 폰 통합 자동 스케줄 타임라인 + 직접 조치 체크리스트 · 모니터 탭: 이 폰 자동화 실적 + 메인폰 백오피스 4종 + 알림
