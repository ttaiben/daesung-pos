# 대성식품 POS

충북 단양 고수동굴 앞 식품·음료 매장 **대성식품 (Since 1975)** 의 가격 조회·합계 계산 웹앱입니다.
휴대폰으로 바코드를 찍으면 가격이 나오고, 담은 상품의 합계가 계산됩니다.

**앱 주소: https://ttaiben.github.io/daesung-pos/**

## 한눈에 보기

| 구분 | 내용 |
|---|---|
| 화면(프론트엔드) | `index.html` 파일 하나 (HTML + CSS + JavaScript, 빌드 과정 없음) |
| 웹 서버 | GitHub Pages (`main` 브랜치, HTTPS) |
| 데이터베이스 | Supabase (PostgreSQL) |
| 별도 서버 프로그램 | 없음. 브라우저가 Supabase에 직접 연결 |
| 로그인 | 없음 |

```
휴대폰·PC 브라우저
   │
   ├─ 화면 파일 ──────────▶ GitHub Pages (index.html, logo.png)
   │
   └─ 상품·매출 데이터 ───▶ Supabase (products, sales 테이블)
```

## 주요 기능

- **바코드 스캔:** 휴대폰 카메라, 블루투스·USB 스캐너, 번호 직접 입력
- **상품 검색:** 상품명 또는 바코드로 검색
- **장바구니:** 수량 조절, 삭제, 합계
- **아이스크림 빠른 버튼:** 바코드 없이 눌러서 담기 (바, 콘, 쭈쭈바, 설레임, 젤라또)
- **계산 완료:** 매출로 기록. 실제 결제는 앱 밖에서 진행
- **상품관리:** 등록, 수정, 삭제. 등록되지 않은 바코드를 찍으면 등록 창이 열림
- **매출:** 날짜별 합계와 내역 조회, 계산 취소
- **설정:** Supabase 연결 정보 변경, 연결 상태 확인

## 데이터베이스

- 서비스: Supabase
- 프로젝트 ID: `ikebgfykdluafgmzuqqd`
- API 주소: `https://ikebgfykdluafgmzuqqd.supabase.co`
- 관리 화면: https://supabase.com/dashboard/project/ikebgfykdluafgmzuqqd (계정 로그인 필요)

2026년 11월 이전에 쓰던 프로젝트(`ofnfbjbpryqltxwwotkm`)는 더 이상 사용하지 않습니다.
예전 주소가 저장된 기기는 앱을 열 때 자동으로 새 프로젝트로 바뀝니다.

### `products`: 상품

| 컬럼 | 형식 | 설명 |
|---|---|---|
| `id` | uuid | 기본 키 (자동 생성) |
| `barcode` | text | 바코드. 중복 불가 |
| `name` | text | 상품명. 필수 |
| `price` | integer | 가격(원). 필수 |
| `category` | text | 분류 (과자, 사탕·젤리 등) |
| `created_at` | timestamptz | 등록 시각 |
| `updated_at` | timestamptz | 수정 시각 (자동 갱신) |

### `sales`: 매출

「계산 완료」를 누를 때마다 한 줄씩 쌓입니다.

| 컬럼 | 형식 | 설명 |
|---|---|---|
| `id` | uuid | 기본 키 (자동 생성) |
| `created_at` | timestamptz | 계산 시각 |
| `total` | integer | 합계(원) |
| `item_count` | integer | 상품 개수 (수량 합) |
| `items` | jsonb | 계산 당시의 상품 목록 `[{barcode, name, price, qty}]` |

### 브라우저에 저장되는 값

Supabase 연결 정보만 각 기기의 `localStorage`에 저장합니다 (`daesung_supabase_url`, `daesung_supabase_key`).
장바구니는 저장하지 않으므로 새로고침하면 비워집니다.

## 바코드 인식

| 방식 | 사용 기술 |
|---|---|
| 안드로이드 크롬 | 브라우저 내장 `BarcodeDetector` |
| 그 외 (주로 아이폰) | `html5-qrcode` 2.3.8 |
| 블루투스·USB 스캐너 | 키보드(HID) 모드. 번호 + Enter 입력을 인식 |

- 카메라 인식 형식: EAN-13, EAN-8, UPC-A
- 카메라로 읽은 번호는 체크섬이 맞을 때만 받아들여 오인식을 줄입니다.

## 외부 라이브러리

CDN에서 불러오므로 따로 설치하지 않습니다.

- `@supabase/supabase-js` v2
- `html5-qrcode` 2.3.8
- Google Fonts: Gowun Batang

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 전체 |
| `logo.png` | 화면 상단 로고, 파비콘 |
| `logo_horizon.png` | 가로형 로고 (현재 미사용) |

## 수정과 배포

1. `index.html`을 고칩니다.
2. `main` 브랜치에 올립니다.
3. 잠시 뒤 앱 주소에 자동으로 반영됩니다.

- **상품 가격**은 앱의 상품관리 탭에서 고칩니다. 배포할 필요가 없습니다.
- **아이스크림 버튼 가격**은 `index.html`의 `QUICK_ITEMS`에서 고친 뒤 배포합니다.

## 문제가 생겼을 때

| 증상 | 확인할 것 |
|---|---|
| 예전 화면이 보임 | 새로고침하거나 시크릿 창으로 열기 |
| 카메라가 안 열림 | 카카오톡 등 앱 안의 브라우저 대신 크롬으로 열고 카메라 권한 허용 |
| 상품이 조회되지 않음 | 설정 탭의 연결 상태와 인터넷 연결 확인 |
| 연결 실패가 계속됨 | Supabase 관리 화면에서 프로젝트가 일시 정지됐는지 확인 |
