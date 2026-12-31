# 한국인 해외여행 5G 이심(eSIM) · 통신 3사 로밍 비교 · 국내 정발 갤럭시 EID 호환 · 무료 전자입국신고서 오픈 가이드 (2026–2027)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-38bdf8.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Korean Store](https://img.shields.io/badge/UYO_eSIM-한국어_공식_스토어_(KRW_직결제)-34d399.svg)](https://www.uyosim.com/ko)
[![Open Dataset](https://img.shields.io/badge/CSV_Dataset-136개국_2,388개_플랜-f59e0b.svg)](./data/)

미국 등록 법인 **UYO LLC** 엔지니어링 팀이 관리·공개하는 **한국 출국 여행자 전용 해외 로밍·eSIM 기술 레퍼런스 및 CC BY 4.0 오픈 데이터 저장소**입니다.

---

## 핵심 오픈 데이터 및 무료 한국어 웹 도구

| 분류 | 오픈 리소스 / 무료 웹 도구 (회원가입 · 광고 없음) | 주요 해결 문제 |
| :--- | :--- | :--- |
| **로밍 요금 비교** | [통신 3사 로밍(SKT baro·KT·U+) & 유심사·도시락 vs UYO 1:1 비교표](https://www.uyosim.com/ko/compare/uyo-vs-usimsa-dosirak-skt-roaming) | 6~24GB 구간 요금, FUP 핫스팟 제한, 환불 규정 객관 비교 |
| **절감액 계산기** | [한국어 로밍 요금 절감 계산기 (`/ko/tools/roaming-bill-calculator`)](https://www.uyosim.com/ko/tools/roaming-bill-calculator) | SKT baro / KT / LG U+ 대비 여행 일수·인원별 원화 절감액 즉시 계산 |
| **단말기 EID 확인** | [국내 정발 갤럭시 · 아이폰 eSIM 호환 실시간 검색기 (`/ko/compatibility`)](https://www.uyosim.com/ko/compatibility) | 국내 정발 갤럭시 S23·폴드4+ 지원 vs 국내판 S22 이하 미지원 판별 |
| **무료 입국신고서** | [대한민국 여권(`KR`) 공식 무료 전자입국신고서 모음 (`/ko/tools/digital-arrival-cards`)](https://www.uyosim.com/ko/tools/digital-arrival-cards) | 태국 TDAC · 말레이시아 MDAC · 싱가포르 SGAC · 발리 유료 대행 피싱 방지 |
| **출구 IP 매트릭스** | [아시아 3GPP 로밍 출구 IP & ChatGPT·Claude·카톡 실측표 (`/ko/tools/exit-ip-matrix`)](https://www.uyosim.com/ko/tools/exit-ip-matrix) | 홍콩(HK) IP AI 차단 회피 · 싱가포르/영국 비홍콩 게이트웨이 검증 |

---

## 1. 인기 해외여행 노선별 요금 · 접속 통신망 · 출구 IP 요약 (원화 `KRW` · 카카오페이 · 네이버페이 직결제)

해외 달러(`USD`) 전용 앱 결제 시 발생하는 이중환전(DCC) 및 카드사 해외수수료 없이, 표시된 원화 확정 금액 그대로 결제됩니다.

| 여행 국가 · 도시 | UYO 5GB/30일 | UYO 10GB/30일 | SKT baro (6GB/12GB) | 현지 1군 5G 접속망 | 해외 출구 IP | 한국어 요금제 & 가이드 |
| :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| **일본** (오사카·도쿄·후쿠오카·삿포로) | US$7.99 | **US$10.99** | ₩39,000 / ₩59,000 | NTT 도코모 / KDDI / 소프트뱅크 | JP / SG | [일본 eSIM](https://www.uyosim.com/ko/esim/japan) · [가이드](https://www.uyosim.com/ko/guides/japan-osaka-tokyo-fukuoka-esim-krw-kakaopay-guide) |
| **태국** (방콕·치앙마이·푸켓 + 무료 TDAC) | US$6.49 | **US$9.49** | ₩39,000 / ₩59,000 | AIS / DTAC True 5G | SG / ID / GB | [태국 eSIM](https://www.uyosim.com/ko/esim/thailand) · [치앙마이/TDAC 가이드](https://www.uyosim.com/ko/guides/thailand-bangkok-chiangmai-phuket-tdac-esim-ais-5g-guide) |
| **베트남** (다낭·나트랑·푸꾸옥) | US$6.99 | **US$9.99** | ₩39,000 / ₩59,000 | Viettel / Vinaphone | SG / GB | [베트남 eSIM](https://www.uyosim.com/ko/esim/vietnam) · [동남아 가이드](https://www.uyosim.com/ko/guides/vietnam-danang-thailand-bangkok-esim-comparison-guide) |
| **대만** (타이베이·가오슝 무실명) | US$7.99 | **US$12.49** | ₩39,000 / ₩59,000 | Taiwan Mobile (여권 eKYC 생략) | SG | [대만 eSIM](https://www.uyosim.com/ko/esim/taiwan) · [가이드](https://www.uyosim.com/ko/guides/taiwan-taipei-kaohsiung-esim-no-id-upload-krw-guide) |
| **홍콩 · 마카오** (무실명 · 홍콩 내 ChatGPT 지원) | US$11.99 | **US$14.99** | ₩39,000 / ₩59,000 | CSL / 3HK / CTM | **SG (비홍콩 출구)** | [중화권 통합](https://www.uyosim.com/ko/esim/china-hong-kong-macau) · [가이드](https://www.uyosim.com/ko/guides/hong-kong-macau-cotai-no-id-upload-5g-esim-krw-guide) |
| **중국 본토** (상하이·칭다오·장가계 107Mbps 실측) | US$9.99 | **US$14.99** | ₩39,000 / ₩59,000 | 차이나모바일 / 유니콤 / 텔레콤 | **SG / GB (비홍콩)** | [중국 eSIM](https://www.uyosim.com/ko/esim/china) · [실측 캡처](https://www.uyosim.com/ko/tests/china) |
| **인도네시아 · 발리** (공항 IMEI 등록 면제) | US$9.49 | **US$13.49** | ₩39,000 / ₩59,000 | Telkomsel 광역 커버리지 | SG / GB | [발리 eSIM](https://www.uyosim.com/ko/esim/indonesia) · [발리/코타 가이드](https://www.uyosim.com/ko/guides/bali-indonesia-malaysia-kota-kinabalu-5g-esim-krw-guide) |
| **말레이시아** (코타키나발루·쿠알라룸푸르) | US$4.99 | **US$6.99** | ₩39,000 / ₩59,000 | CelcomDigi / Maxis 5G | SG | [말레이시아 eSIM](https://www.uyosim.com/ko/esim/malaysia) |
| **싱가포르 & 호주** (시드니·멜버른 `+61` 번호 옵션) | US$6.99~ | **US$10.99~** | ₩39,000 / ₩59,000 | Singtel / Optus / Vodafone | SG / AU | [싱가포르 eSIM](https://www.uyosim.com/ko/esim/singapore) · [싱가포르/호주 가이드](https://www.uyosim.com/ko/guides/singapore-australia-sydney-melbourne-5g-esim-krw-guide) |
| **유럽 32~34개국** (영국·스위스 포함 `+33` 번호 옵션) | US$8.99 | **US$13.99** | ₩39,000 / ₩59,000 | Vodafone / Orange / EE | FR / GB / NL | [유럽 eSIM](https://www.uyosim.com/ko/esim/europe) · [유럽 번호 가이드](https://www.uyosim.com/ko/guides/europe-35-countries-uk-esim-phone-number-roaming-guide) |
| **영국 단독 54종** (런던·EPL 직관 · `+44` EE 번호 22~120GB) | US$6.99 | **US$10.99** | ₩39,000 / ₩59,000 | EE / O2 / Vodafone UK / Three | **GB (영국 IP)** | [영국 54종](https://www.uyosim.com/ko/esim/uk) · [런던·EPL 가이드](https://www.uyosim.com/ko/guides/uk-london-epl-5g-esim-plus44-phone-number-krw-guide) |
| **미국 본토 · 하와이 52종** (`+1` 번호 · 5Mbps 무제한) | US$9.99 | **US$13.99** | ₩39,000 / ₩59,000 | Verizon / AT&T / T-Mobile | **US (미국 IP)** | [미국 52종](https://www.uyosim.com/ko/esim/usa) · [미국/하와이 가이드](https://www.uyosim.com/ko/guides/usa-hawaii-guam-5g-esim-phone-number-uber-krw-guide) |
| **튀르키예 & 두바이 경유** (BTK 차단 대비 출국 전 필수 설치) | US$6.99 | **US$10.99** | ₩39,000 / ₩59,000 | Vodafone TR / Türk Telekom / Turkcell | FR / NL / GB | [튀르키예 eSIM](https://www.uyosim.com/ko/esim/turkey) · [출국 전 가이드](https://www.uyosim.com/ko/guides/turkey-istanbul-cappadocia-dubai-esim-pre-flight-krw-guide) |

---

## 2. 저장소 내 수록 문서 및 CSV 데이터셋

- [`data/korea-roaming-vs-esim-2026.csv`](./data/korea-roaming-vs-esim-2026.csv) — 한국 주요 11개 해외여행 노선별 SKT baro / 로컬 리셀러 / UYO 5G eSIM 요금 및 출구 IP 비교 CSV
- [`data/korea-galaxy-iphone-esim-models-2026.csv`](./data/korea-galaxy-iphone-esim-models-2026.csv) — 한국 국내 정발 삼성 갤럭시(S23·폴드4+ 지원 vs 국내판 S22 이하 미지원) 및 아이폰 eSIM 지원 기종 CSV
- [`guides/01-galaxy-iphone-eid-check.md`](./guides/01-galaxy-iphone-eid-check.md) — 국내 정발 갤럭시 · 아이폰 `*#06#` EID 3초 확인 및 한국 은행 SMS 무료 수신 듀얼심 설정
- [`guides/02-hongkong-vs-singapore-exit-ip.md`](./guides/02-hongkong-vs-singapore-exit-ip.md) — 중국·홍콩 로밍에서 ChatGPT·Claude·카카오톡 연결을 좌우하는 3GPP S8HR 출구 IP 원리
- [`guides/03-free-official-arrival-cards-kr.md`](./guides/03-free-official-arrival-cards-kr.md) — 태국 TDAC · 말레이시아 MDAC · 싱가포르 SGAC · 일본 Visit Japan Web 한국 여권 무료 제출 체크리스트
- [`guides/04-uk-london-epl-and-turkey-btk-pre-flight-kr.md`](./guides/04-uk-london-epl-and-turkey-btk-pre-flight-kr.md) — 영국 런던·EPL 54종(+44 EE 번호) & 튀르키예 BTK 차단 대비 출국 전 필수 설치 가이드
- [`guides/05-long-term-365-day-reloadable-esim-non-hk-exit-kr.md`](./guides/05-long-term-365-day-reloadable-esim-non-hk-exit-kr.md) — 365일·180일 장기 해외 eSIM 16종 비교 & 재설치 없는 동일 ICCID 재충전 가이드 ([웹페이지](https://uyosim.github.io/korea-overseas-travel-esim-guide/long-term-365-day-esim/) · [공식 장기 허브](https://www.uyosim.com/ko/esim/long-term))

---

## 라이선스 및 공식 채널

- **데이터 라이선스**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (출처 표기 시 자유 인용·재배포 가능)
- **한국어 공식 스토어**: https://www.uyosim.com/ko
- **공식 한국어 기술 블로그**: https://uyoesim.tistory.com · https://velog.io/@uyosim
- **글로벌 2,388개 플랜 라우팅 원본 저장소**: https://github.com/uyosim/asia-esim-routing-matrix
