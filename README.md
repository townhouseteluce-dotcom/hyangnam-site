# 향남역 그로브 스위첸 · 공식 홍보 홈페이지

- 도메인: **향남스위첸4억대.kr** (`xn--4-6v7e53dt6zgtdn9b99qg3r.kr`)
- 운영: 하우스링(HOUSE RING) · 분양 상담 010-4825-7879
- 구성: 정적 HTML 1장(`index.html`) + `assets/` 이미지. 빌드 도구·프레임워크 없음.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 전체 페이지(HTML·CSS·JS 인라인). 수정은 원본 소스에서 |
| `assets/hero-01~05` | 상단 슬라이드(1920×1080) |
| `assets/gal-*` | 갤러리·입지 섹션 이미지(1400×1050 크롭) |
| `assets/plan-84.jpg` | 전용 84㎡ 평면도 |
| `assets/og-hyangnam.jpg` | 카카오톡·SNS 공유 이미지(1200×630) |
| `assets/favicon.png`, `logo-mark-gold.png` | 파비콘·로고 |
| `CNAME` / `robots.txt` / `sitemap.xml` | GitHub Pages 도메인·검색 설정 |

## 수정 방법 (원본 소스)

배포본을 직접 고치지 말고 아래에서 고친 뒤 다시 빌드합니다.

```
work/site-build/hyangnam.src.html   # 본문(HTML)
work/site-build/base.css            # 텔루체 사이트에서 가져온 공통 디자인 시스템
work/site-build/extra.css           # 이 페이지용 추가 스타일
work/site-build/build_assets.py     # 이미지 리사이즈·OG 생성
work/site-build/build.py            # CSS 주입 → deploy/hyangnam-site 생성
```

```
python3 work/site-build/build_assets.py   # 이미지 소스가 바뀌었을 때만
python3 work/site-build/build.py
```

## GA4

`index.html` 상단 스크립트의 `var id=''` 에 측정 ID(`G-XXXXXXXXXX`)를 넣으면 바로 수집이 시작됩니다.
현재는 ID가 비어 있어 아무것도 전송하지 않습니다(하우스링·텔루체 속성에 섞이지 않게 하기 위함).

## 배포 (GitHub Pages)

1. 새 저장소를 만들고 이 폴더 내용을 그대로 올립니다(`.nojekyll` 포함).
2. Settings → Pages → Branch `main` / root.
3. Custom domain에 `xn--4-6v7e53dt6zgtdn9b99qg3r.kr` 입력(=`CNAME` 파일과 동일), Enforce HTTPS.
4. 도메인 등록기관에서 CNAME/A 레코드를 GitHub Pages로 연결.

## 콘텐츠 기준·주의

- 분양가: 28평(전용 71㎡) 4억 7천만 원대 / 33평(전용 84㎡) 5억 4천만 원대 — 현장 안내 기준, 변동 가능 문구 필수.
- 입주 2029년 6월 예정, 모집공고 일정 미정.
- **단지 내 실내 수영장 없음** — 향남복합문화센터(도보권, 25m 8레인)로 안내.
- **신안산선 향남 연장**: 실시설계 중, 개통 목표 2030년. `2028 개통`·`여의도 60분대` 표현 금지.
- 금지 문구: `010-8720-2916`, `031-637-0106`, 실명 `김경민`, `원스톱 케어`, `2호 입주 고객님`, `태양광`, `비바싱크`, `삼성TV`.
- **네이버 톡톡은 넣지 않는다**(`wfuyhez`는 텔루체 채널이라 상호 노출 위험). 연결은 전화 `010-4825-7879`·문자(`sms:+821048257879`)·상담신청 폼 세 가지로만 한다.
