## 신지섭 · 백엔드 개발자

Java·Kotlin과 Spring Boot로 서버를 만듭니다.
기능을 만든 뒤에는 장애가 나는 상황을 테스트로 다시 만들어 보고, 그때 드러난 주문·결제 문제를 고쳐 왔습니다.

연락처: wltjq1203@icloud.com

**[이력서 PDF 다운로드](https://github.com/tlswltjq/tlswltjq/raw/main/resume.pdf)**

<br>

### 프로젝트

**[게임 스토어 백엔드](https://github.com/tlswltjq/esd-platform)** · 개인 프로젝트 · 2026.08 ~ 진행 중

게임 등록부터 구매, 결제, 환불, 다운로드까지 다루는 서비스입니다. 주문·결제·이용권을 서비스별로 나누고 Kafka 이벤트로 연결했습니다.

- Kafka를 재시작하면 신규 주문의 32.5~37.5%가 실패했습니다. 이벤트 릴레이 트랜잭션의 MySQL 갭 락이 원인이었고, 릴레이 트랜잭션만 READ COMMITTED로 바꿔 실패율을 0%로 낮췄습니다.
- 저장소 장애 중 정상 결제 8건이 자동 환불됐습니다. 지급 실패가 확인된 주문만 환불하고 확인할 수 없는 주문은 보류하게 바꿔, 같은 테스트에서 0건이 됐습니다.
- Outbox 이벤트 발행에서 같은 주문의 순서는 지키고 다른 주문은 병렬로 보내, 처리량을 초당 138건에서 480.5건으로 높였습니다.

`Java 21` `Spring Boot` `Kafka` `MySQL` `Redis` `Testcontainers` `ArchUnit`

**수집형 RPG 게임 서버** · 개인 프로젝트 · 2026.05 ~ 2026.07 · 저장소 비공개

전투, 뽑기, 시즌 정산, 웹 상점을 다시 구현한 게임 서버입니다. Kotlin과 Spring Boot로 게이트웨이, 인증, 게임, 상점 서버를 나눠 개발하고 테스트 서버에 배포했습니다.

- 게임 DB 69개 테이블을 Flyway 관리로 옮기고, 조회와 삽입 오류를 일으킨 스키마 불일치를 바로잡았습니다.
- 동시 구매가 몰리면 웹 상점 주문이 모두 멈췄습니다. 주문 하나가 DB 연결을 두 개씩 잡는 구조를 연결 하나 안에서 처리하도록 고쳤습니다.

`Kotlin` `Spring Boot` `Spring Cloud Gateway` `Spring Data JPA` `MySQL` `Redis`

**간편 송금 페이 서버** · 개인 프로젝트 · 2026.02 ~ 2026.04 · 저장소 비공개

- 같은 계좌에 동시에 들어온 입출금이 서로를 덮어써 잔액이 틀어졌습니다. 잔액을 UPDATE 한 문장에서 더하고 빼도록 바꾸고, 낙관적 락·비관적 락 방식도 구현해 같은 부하로 비교했습니다.
- 계속 실패하는 입금이 다른 송금을 밀어내지 않도록, 정해진 횟수까지만 다시 시도하고 넘으면 보낸 사람에게 돈을 돌려주게 했습니다.

`Java 17` `Spring Boot` `Spring Data JPA` `MySQL` `k6`

**[멘토링·채용 정보 서비스](https://github.com/prgrms-web-devcourse-final-project/WEB6_8_FiveLogic_BE)** · 팀 프로젝트 · 2025.09 ~ 2025.10 · 프로그래머스 데브코스

미디어 처리 파이프라인과 실시간 시그널링을 맡고, 뉴스·댓글 기능을 구현했습니다.

- 큰 영상이 API 서버를 거치지 않도록 Presigned URL로 S3에 바로 올리고, Kafka 알림을 받은 Python 워커가 FFmpeg로 변환하게 했습니다.
- 영상 업로드가 끝나기 전에 뉴스를 작성하면 영상을 찾지 못하던 오류를, 업로드 URL을 발급할 때 영상 정보를 먼저 저장하도록 바꿔 고쳤습니다.
- 제가 올린 PR: [영상 업로드·변환 파이프라인](https://github.com/prgrms-web-devcourse-final-project/WEB6_8_FiveLogic_BE/pull/79) · [WebRTC 시그널링](https://github.com/prgrms-web-devcourse-final-project/WEB6_8_FiveLogic_BE/pull/184) · [업로드 URL 발급 시 영상 정보 먼저 저장](https://github.com/prgrms-web-devcourse-final-project/WEB6_8_FiveLogic_BE/pull/287)

`Java 21` `Spring Boot` `WebSocket(STOMP)` `Kafka` `AWS S3` `FFmpeg`

**촬영 위치·시각 기반 사진 공유 서비스** · 팀 프로젝트 · 2023.09 ~ 2023.12 · 캡스톤디자인 · 저장소 비공개

- 팀장으로 설계와 코드 리뷰를 맡고, 게시글·사진 API와 S3 업로드, 사진의 위치·촬영 시각 추출을 구현했습니다.

`Java 17` `Spring Boot` `Spring Data JPA` `MySQL` `AWS S3`

<br>

### 기술

- **개발:** Java, Kotlin, Spring Boot, Spring Data JPA
- **데이터:** MySQL, Redis, Kafka, Flyway
- **테스트:** JUnit 5, Testcontainers, ArchUnit, k6
- **운영:** Docker Compose, GitHub Actions, Prometheus, Grafana

### 교육

- 코디세이 AI올인원 2기 (2026.08 ~ 진행 중)
- 프로그래머스 데브코스 8기 (2025.05 ~ 2025.10)
- 영진전문대학교 컴퓨터정보계열 (2020.03 ~ 2025.02)
