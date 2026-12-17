# 무료 커스텀 QR 코드 스튜디오 (와이파이 · 명함 · 로고 · SVG/PNG)

매장 와이파이, 모바일 명함(vCard), 메뉴·유튜브 링크를 **브랜드에 맞는 QR 코드**로 만드는 무료 정적 웹도구입니다.
도트·코너 눈 모양, 그라데이션 색, 가운데 로고, 하단 스캔 유도 문구까지 넣고 **최대 2048px PNG와 벡터 SVG**로 저장합니다.

**리다이렉트 단축 주소를 쓰지 않고 내용을 QR 안에 직접 담기 때문에 유효기간이 없습니다.** 회원가입·로그인·워터마크·추적 링크가 없고, QR 생성과 합성 전부가 브라우저 안에서 실행됩니다. 수익화 웹도구 7호입니다.

- 배포 주소: **https://yunhaer.github.io/qr-studio/** (2026-12-17 배포 완료 · 라이브 브라우저 검증 132/132 통과)
- 개인정보처리방침: https://yunhaer.github.io/qr-studio/privacy.html
- 이전 도구: [1호 주식 평단가·양도세 계산기](https://yunhaer.github.io/stock-calc/) · [2호 CB·유상증자 희석 시뮬레이터](https://yunhaer.github.io/dilution-sim/) · [3호 이미지 압축·변환](https://yunhaer.github.io/image-tools/) · [4호 AI 화질 업스케일러](https://yunhaer.github.io/ai-upscaler/) · [5호 PDF 도구](https://yunhaer.github.io/pdf-tools/) · [6호 썸네일 제작기](https://yunhaer.github.io/thumb-maker/)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 도구 본체 — 단일 HTML 안에 CSS + JS(QR 인코딩 라이브러리 + 코어 + UI) 포함. 약 200KB |
| `privacy.html` | 개인정보처리방침 (서버 미전송, 로컬 저장, AdSense·쿠키, 호스팅 로그) |
| `og-image.png` | 1200×630 SNS 공유 카드 — 카드 속 QR도 실제로 읽히는 진짜 QR (`qr-studio-tests/make_og.py`로 생성) |
| `robots.txt` | 전체 허용 + sitemap 주소 |
| `sitemap.xml` | index / privacy 2개 URL (lastmod 2026-12-17) |
| `README.md` | 이 문서 |

## 기능

### 1. 실전 QR 5종
| 종류 | 담기는 문자열 | 비고 |
|---|---|---|
| 링크 | `https://…` | 스킴이 없으면 `https://` 자동 보정, UTM(소스·매체·캠페인) 선택 부착 |
| 와이파이 | `WIFI:T:WPA;S:이름;P:비밀번호;;` | WPA/WPA2/WPA3 · WEP · 개방형(없음), 숨김 SSID, 특수문자(`; , : " \`) 이스케이프 |
| 명함 | vCard 3.0 (`BEGIN:VCARD` … `END:VCARD`) | 이름·전화·이메일·회사·직함·웹사이트, CRLF 줄바꿈 |
| 전화·문자·메일 | `tel:` · `SMSTO:` · `mailto:` | 문자 본문·메일 제목/본문 미리 채우기 |
| 텍스트 | 일반 문자열 | 줄바꿈 유지 |

입력 즉시 검증하고, 잘못된 값(`javascript:` 주소, 형식이 틀린 이메일/전화번호, 용량 초과)은 이유를 화면에 표시합니다.

### 2. 스튜디오 커스터마이징
- **도트 모양 4종** — 사각 · 둥근 사각 · 원형 · 다이아
- **코너 눈(Finder) 4종** — 사각 · 둥근 · 원형 · 리프. 눈 안쪽 점은 눈 모양에 맞춰 자동으로 결정됩니다(혼합 조합은 일부 스캐너가 읽지 못해 제한).
- **색·배경** — 빠른 테마 7종(잉크·클래식·오션·포레스트·선셋·그레이프·네온), 전경 단색/선형·원형 그라데이션(각도 조절), 배경색, **투명 배경**, 바깥 여백(콰이어트 존) 0~8모듈
- **가운데 배지** — 이미지 업로드(PNG·JPG·SVG·WebP, 3MB 이하, 드래그 앤 드롭) 또는 이니셜·이모지(1~4자), 크기 8~32%, 뒤판(plate) 켜기/색
- **하단 프레임 문구** — `스캔해 주세요`, `FREE Wi-Fi`, `메뉴 보기`, `명함 교환`, `인스타 팔로우` 프리셋 + 직접 입력, 문구 색, 카드 테두리
- **오류 복원 등급 L/M/Q/H** — 로고·배지를 넣으면 자동으로 H(30%)로 올리고 알려 줍니다

### 3. 스캔 가능성 실시간 점검
- 전경/배경 **대비비를 WCAG 방식으로 계산**해 `good / ok / warn / bad` 4단계 배지로 표시
- 반전 QR(밝은 코드 + 어두운 배경), 낮은 대비, 투명 배경, 4모듈 미만 여백, 26% 초과 로고, 로고 + 낮은 복원 등급, 고밀도 QR + 원형 도트를 각각 경고
- 저장 크기별 실제 **모듈 픽셀 크기** 표시 (`저장 1024px · 모듈 22px`)

### 4. 저장
- **PNG 512 / 1024 / 2048px** — 모듈 크기를 정수 픽셀로 맞춰 가장자리가 흐려지지 않습니다. 파일명은 `qr-url-1024.png`, `qr-wifi-2048.png` 규칙.
- **SVG 벡터** — 눈·도트·그라데이션·로고(data URI)·문구가 모두 벡터로 들어 있어 현수막·명함 인쇄에 그대로 씁니다.
- `Ctrl+S`(⌘+S)로 즉시 PNG 저장, 담기는 문자열 복사 버튼, 2048px 단축 버튼
- 마지막 설정은 브라우저 `localStorage`에만 저장되고 **초기화** 버튼으로 되돌립니다.

### 5. UI·SEO·수익화
- 모바일·PC 실시간 미리보기(입력 즉시 rAF 없이 동기 렌더 — 캔버스가 작아 즉시 반영), 모바일은 미리보기가 입력 위로
- 다크/라이트 모드, 모든 입력에 label, 탭 `role`/`aria-selected`, `aria-live` 상태, 스킵 링크, `prefers-reduced-motion`
- 한국어 메타태그, canonical·OG·Twitter, `robots.txt`·`sitemap.xml`, JSON-LD(`WebApplication` + `FAQPage` 7문항), FAQ 아코디언 7문항, 애드센스 자리 3곳(`class="ad-slot"`), 1~6호 상호 링크

## 100% 브라우저 처리

- 페이지 로드 시 외부 스크립트·CSS·폰트 요청이 **전혀 없습니다**. QR 인코딩 라이브러리(`qrcode-generator` v1.4.4, MIT)도 HTML 안에 내장했습니다.
- 입력값은 `buildPayload()`가 만든 문자열로 QR 행렬이 되고, 그 행렬을 캔버스/SVG로 그립니다. 어떤 요청에도 내용이 실리지 않습니다.
- 로고 이미지는 `FileReader` → `<img>` → `Canvas.drawImage`로만 처리합니다.
- 다운로드는 `canvas.toBlob()` / `Blob` → `URL.createObjectURL()` → `<a download>`로 기기에 저장합니다.

## 동작 개요

1. `qrcode-generator`로 UTF-8 바이트 모드(숫자·영숫자는 자동으로 더 짧은 모드) QR 행렬을 만듭니다. 버전은 1~40에서 자동 선택되고, 용량을 넘으면 오류 메시지를 돌려줍니다.
2. `buildPlan()`이 **드로잉 플랜**(카드·도트·눈·배지·문구·테두리 아이템 목록 + 레이아웃)을 만듭니다. 캔버스와 SVG가 **같은 플랜**을 그리므로 화면과 저장물이 일치합니다.
3. 레이아웃은 `(모듈 수 + 여백×2)` 칸에 정수 픽셀 모듈을 배분하고 남는 픽셀을 여백/문구 밴드로 보내 **요청한 크기(512·1024·2048)를 정확히** 맞춥니다.
4. 코너 눈은 `outer(7×7) − hole(5×5) + inner(3×3)`을 even-odd로 채워 링 모양을 만들고, 눈 모양별로 모서리 반경을 바꿉니다.
5. 로고는 QR 중앙의 홀수 모듈 구간을 비우고(그 아래 도트를 그리지 않음) 판·이미지·글자를 얹습니다. 그래서 로고가 데이터 모듈을 가려도 복원 여력이 남습니다.

## 검증

테스트 스크립트는 `web-tools/qr-studio-tests/`에 있습니다.

```sh
# 전체: 빌드 → Node 로직 → 정적 → 실제 브라우저(Chromium)
sh web-tools/qr-studio-tests/run_all.sh

# 개별 실행
node   web-tools/qr-studio-tests/run_tests.js          # 코어 로직 + 독립 디코더(jsQR) 왕복
python3 web-tools/qr-studio-tests/check_static.py      # 마크업/SEO/JSON-LD/접근성/CSS/파일 구성
python3 web-tools/qr-studio-tests/run_browser_test.py  # 실제 Chromium: 5종 생성·스타일·로고·다운로드 디코딩
```

- Node가 PATH에 없으면 Playwright 드라이버의 Node(`/workspace/.local/lib/python3.12/site-packages/playwright/driver/node`)를 사용합니다(`run_all.sh`가 자동 탐색).
- `run_browser_test.py`는 Playwright Chromium(`/workspace/.cache/ms-playwright/chromium_headless_shell-1259`)과 공유 라이브러리(`/workspace/.local/sysroot`)를 사용합니다. 없으면 `run_all.sh`가 브라우저 단계를 건너뜁니다.
- 검증에 쓰는 디코더는 **jsQR 1.4.0** 으로, 인코더(qrcode-generator)와 다른 구현입니다. 즉 “우리 코드가 우리 코드를 읽는다”가 아니라 실제 스캐너에 가까운 독립 검증입니다.
- 픽스처 재생성: `python3 web-tools/qr-studio-tests/make_fixtures.py`, OG 이미지: `python3 web-tools/qr-studio-tests/make_og.py`
- 페이지 조각(`head.html`·`body.html`·`qrcore.js`·`ui.js`)을 고쳤을 때는 `sh web-tools/qr-studio-tests/build.sh`로 `index.html`을 다시 합칩니다. 정적 검증이 조각과 산출물의 **바이트 단위 일치**를 확인합니다.

### 최근 검증 결과 (2026-12-17 · 이 저장소에서 직접 실행)

- **Node 검증: `NODE PASS 275 / FAIL 0`** — `qrcore.js`를 vm에서 그대로 실행
  - 페이로드: URL 보정(`example.com`→`https://…`), `javascript:`·`data:`·`ftp:` 거부, UTM 병합·기존 파라미터 보존, 와이파이 이스케이프(`; , : " \`), nopass/H:true, WEP 안내, vCard 3.0 필드·CRLF·이스케이프·이메일 검증, `tel:`/`SMSTO:`/`mailto:` 인코딩, 텍스트 줄바꿈
  - 인코딩: 버전 자동 선택(HELLO→v1), EC별 버전 증가, 한글 UTF-8, 3000자 초과 오류, **독립 디코더로 5종 페이로드 왕복 일치**
  - 레이아웃: 256/512/1024/2048 모두 결과 크기 일치, 모듈 정수, 프레임 밴드·여백 관계식, 여백 0, 초고밀도
  - 플랜: 코너 눈 3개·7/5/3모듈 기하, 파인더 영역 도트 제외, **로고 홀 아래 도트 제거**, 카드/문구/테두리 유무, 도트 shape 반영
  - SVG: viewBox·크기·path·evenodd 3개·XML 이스케이프·선형/원형 그라데이션 defs·로고 data URI·투명 배경
  - 대비: 흑백 21:1, 위험/경고 경계, 반전 감지, 로고·여백·투명·프레임 경고, **테마 7종 모두 대비 4.5:1 이상**
  - 상태: 잘못된 값 보정(크기 2048 상한, 여백 8 상한, 색·모드·로고 fallback), 직렬화 왕복, 파일명 규칙, 빌드 산출물 일치
- **정적 검증: `STATIC PASS 242 / FAIL 0`**
  - 파일 6종·크기, 태그 짝·id 중복·label for 대상·외부 리소스 0
  - SEO 메타 20여 종(canonical·og·twitter·theme-color·파비콘), JSON-LD(`WebApplication` + `FAQPage 7문항`, 화면 FAQ 문항과 일치)
  - 요구 기능 흔적(모드 5·도트 4·눈 4·EC 4·테마 7·크기 3·프레임 프리셋·로고 업로드·대비 배지·PNG/SVG·애드센스 3·1~6호 링크)
  - 접근성(모든 입력 label, 모든 버튼 텍스트, img alt, range min/max, 탭 role, aria-live), CSS(중괄호·미디어쿼리 4+·다크·인쇄·포커스·비활성)
  - privacy/robots/sitemap(파싱)/OG(1200×630)/README, `index.html` == build-src 합계
- **실제 브라우저 검증: `BROWSER PASS 132 / FAIL 0`** (데스크톱 1280×1000 · 모바일 390×844 · 다크 모드)
  - 기본 QR이 기본 주소로 **디코딩**, 대비 배지 good
  - 5종 입력 → **모두 디코딩 일치**(와이파이 한글 SSID, vCard CRLF, `SMSTO:`, `mailto:`, 줄바꿈 텍스트, UTM 포함)
  - **도트 4 × 눈 4 = 16조합 전부 디코딩**, 고밀도(긴 주소) + 다이아·리프 조합도 디코딩
  - 테마 7종·선형/원형 그라데이션·각도·사용자 색·여백 0·투명 배경 모두 디코딩, 여백 0 경고 표시
  - 희미한 색 → `bad` 배지와 경고 문구
  - 로고: 이니셜(CAFE)·이모지(☕)·PNG·JPG 업로드·판 끄기 모두 디코딩, **로고 넣으면 EC 자동 H**, 30% 경고, 이미지가 아닌 파일 거부
  - 프레임: 문구 변경·프리셋·테두리 끄기·프레임 끄기 모두 디코딩
  - 다운로드 실측: `qr-url-1024.png` 1024×1024·디코딩 일치, 512/2048 크기 일치·디코딩, **SVG 를 이미지로 렌더해 디코딩**, 스타일+로고 SVG 디코딩, 투명 PNG 모서리 알파 0
  - 오류: `javascript:` 거부·버튼 비활성·빈 상태 안내, 2600자 초과 안내 후 복구
  - 접근성: 입력 label 100%, 버튼 텍스트 100%, 클립보드 복사 일치, `Ctrl+S` 저장, 새로고침 후 설정 유지, 초기화 동작
  - 페이지가 **외부 HTTP 요청 0건**, 콘솔/페이지 오류 0건, 모바일 가로 스크롤 없음·미리보기가 입력 위
- 산출물: 스크린샷 13장과 내려받은 PNG·SVG 파일은 `web-tools/qr-studio-tests/artifacts/`에 있습니다.

### 외부 의존 0 — CDN 대신 내장

`qrcode-generator` v1.4.4 는 jsDelivr 에서 받아 **HTML 안에 그대로 넣었습니다.** 런타임에 네트워크 요청이 없으므로 CDN 장애·CORS·버전 변경의 영향을 받지 않고, 오프라인에서도 동작합니다.
받아 온 원본 URL 이 지금도 유효한지(HTTP 200 + `access-control-allow-origin: *`)는 `python3 web-tools/qr-studio-tests/verify_cdn.py` 로 확인하며 결과를 `cdn-report.json` 에 남깁니다 (2026-12-17 확인: 두 URL 모두 200 + CORS `*`).
혹시 라이브러리가 없거나 로드되지 않은 환경이라도 `QRS.encode()` 가 “QR 생성 엔진을 불러오지 못했습니다. 페이지를 새로고침해 주세요.”라는 안내를 돌려주고 화면에 표시합니다.

## 배포

2026-12-17 배포 완료. GitHub Pages 저장소 `yunhaer/qr-studio`(Public)의 `main` 브랜치 루트에 이 폴더의 파일 6개가 올라가 있고, `Settings → Pages`는 `Deploy from a branch` · `main` · `/(root)` · Enforce HTTPS로 설정되어 있습니다.
`canonical`, `og:url`, `og:image`, `sitemap.xml`, `robots.txt` 모두 `https://yunhaer.github.io/qr-studio/` 기준으로 맞춰져 있습니다.
파일을 고칠 때는 이 폴더의 파일을 원격 `main`에 반영하면 1~2분 안에 라이브에 반영됩니다.

## 주의

- 와이파이 QR에는 **비밀번호가 그대로 들어 있습니다.** 보는 사람은 누구나 읽을 수 있으니 매장·사무실의 게스트용으로 쓰고, 주기적으로 비밀번호를 바꾸세요.
- QR에 담은 주소가 나중에 바뀌면 이미 인쇄한 QR은 열리지 않습니다. 이 도구는 리다이렉트 추적을 하지 않습니다(그래서 만료도 없습니다).
- 광고는 아직 넣지 않았고 자리(`class="ad-slot"`) 3곳만 마련해 두었습니다. AdSense 코드를 넣을 때 `privacy.html`의 “도입 예정” 문구를 함께 갱신하세요.
- 업로드한 로고·상표의 사용 권한은 사용자가 확인해야 하며, QR이 가리키는 내용의 책임은 게시자에게 있습니다.
- 라이브러리: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) v1.4.4 (MIT, Copyright (c) 2009 Kazuhiko Arase) — HTML 안에 출처와 라이선스를 표기해 내장했습니다.
