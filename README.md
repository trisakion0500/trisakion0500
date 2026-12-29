# trisakion0500

백엔드/게임서버 개발자입니다. 라이브 게임 서비스와 인증·결제·운영툴 같은 게임 플랫폼을 만들어 왔고, Node.js/TypeScript와 Stored Procedure 기반 MySQL을 주로 씁니다.

포트폴리오 전체 보기: https://claude.ai/artifact/HpCKNMw8WAhvfUjzmB78ec

## 프로젝트

**직접 실행해 보기:** coupon_platform은 Docker만 있으면 레포를 받지 않고도 관리 화면까지 띄워 볼 수 있습니다. → [실행 방법](https://github.com/trisakion0500/coupon_platform#docker로-바로-실행하기)

| 프로젝트 | 설명 | 핵심 기술 |
|---|---|---|
| [gm_platform](https://github.com/trisakion0500/gm_platform) · [다이어그램](https://trisakion0500.github.io/gm_platform/diagrams/) | API의 요청/응답 파라미터를 등록하면 입력 폼과 결과 화면이 자동으로 만들어지는 게임 운영툴 | Node.js 22, Express, TypeScript, MySQL 8.4(SP 전용), React 19, MCP, RAG(Qdrant) |
| [coupon_platform](https://github.com/trisakion0500/coupon_platform) · [다이어그램](https://trisakion0500.github.io/coupon_platform/diagrams/) | 여러 게임이 함께 쓰는 멀티테넌트 쿠폰 발급/사용 서버 | Node.js 22, NestJS, TypeScript, MySQL 8.4(SP 전용), Redis, React 18, Docker Compose |
| [trisakion-dev-convention-skill](https://github.com/trisakion0500/trisakion-dev-convention-skill) | SP, 동시성, 보안 개발 컨벤션을 Claude Code 스킬로 만들고, 그 기준으로 코드를 검증하는 서브에이전트를 붙인 프로젝트. gm_platform과 coupon_platform에 적용 중입니다 | Claude Code 스킬/서브에이전트, Node.js(커밋 전 크리덴셜 스캔) |
| [enhance-or-bust](https://github.com/trisakion0500/enhance-or-bust) · [다이어그램](https://trisakion0500.github.io/enhance-or-bust/diagrams/) | 강화에 실패하면 카드가 파괴될 수 있는 방치형 RPG. gm_platform, coupon_platform 연동을 검증하는 게임서버로, 확률과 전투 판정을 모두 서버가 계산합니다 | Node.js 22, Express, TypeScript, MongoDB(낙관적 락, 트랜잭션, Change Streams), Redis |
| [podium-de](https://github.com/trisakion0500/podium-de) · [다이어그램](https://trisakion0500.github.io/podium-de/diagrams/) | 시즌 랭킹, 정산, 보상 전달을 맡는 싱글테넌트 랭킹 플랫폼. MySQL이 원장이고 Redis는 다시 만들 수 있는 순위표입니다 | Node.js 22, Fastify 5, TypeScript, MySQL 8.4(SP 전용, 파티션), Redis 7.4 |

각 프로젝트의 한계와 개선 과제는 해당 레포 README에 적어 두었습니다.

## 아키텍처 다이어그램

- [LiveOps 연동 (게임서버 · 운영툴 · 쿠폰)](https://trisakion0500.github.io/trisakion0500/liveops/)
- [gm_platform](https://trisakion0500.github.io/gm_platform/diagrams/)
- [coupon_platform](https://trisakion0500.github.io/coupon_platform/diagrams/)
- [enhance-or-bust](https://trisakion0500.github.io/enhance-or-bust/diagrams/)
- [podium-de](https://trisakion0500.github.io/podium-de/diagrams/)

## LiveOps 연동

게임서버(enhance-or-bust)를 가운데 두고 운영툴과 쿠폰 서버가 서버 간 호출(S2S)로 연결됩니다.

- **gm_platform → enhance-or-bust**: 운영자가 플레이어와 로그를 조회하고, 우편을 지급하고, 기획 데이터를 저장합니다. `X-API-Key`로 인증합니다. 실행자 식별용 `X-GM-*` 헤더를 함께 보내 우편 지급 시 enhance-or-bust 감사 로그에 실제 운영자가 남습니다.
- **enhance-or-bust → coupon_platform**: 쿠폰 사용을 확정(reserve)하고, 우편으로 보상을 지급한 뒤 결과를 알립니다(confirm). API Key와 HMAC-SHA256 서명으로 인증합니다.
- **podium-de 연동은 예정**입니다. 아직 enhance-or-bust와 연결하는 코드가 없습니다.

다이어그램: [브라우저에서 바로 보기](https://trisakion0500.github.io/trisakion0500/liveops/)

원본은 [`liveops/`](liveops/) 폴더에 있습니다.

| 다이어그램 | 원본 |
|---|---|
| 통합 시스템 | [HTML](https://trisakion0500.github.io/trisakion0500/liveops/integration-system.html) · [JSON](liveops/integration-system.json) |
| 쿠폰 사용 흐름 | [HTML](https://trisakion0500.github.io/trisakion0500/liveops/integration-sequence-coupon.html) · [JSON](liveops/integration-sequence-coupon.json) |
| GM 운영 흐름 | [HTML](https://trisakion0500.github.io/trisakion0500/liveops/integration-sequence-gm.html) · [JSON](liveops/integration-sequence-gm.json) |

## 어디부터 보면 되는지

1. [LiveOps 연동 다이어그램](https://trisakion0500.github.io/trisakion0500/liveops/)에서 세 서버가 어떻게 나뉘고 연결되는지 봅니다.
2. [gm_platform](https://github.com/trisakion0500/gm_platform#주요-기능)의 "주요 기능"에서 운영자 승인 워크플로우와 감사 로그를, ["기술 스택"](https://github.com/trisakion0500/gm_platform#기술-스택)의 MCP 서버 설명에서 역할별 MCP tool 제한을 봅니다.
3. [coupon_platform](https://github.com/trisakion0500/coupon_platform#기술적-도전과-해결)의 "기술적 도전과 해결"에서 S2S 인증, 멱등성, 동시성 처리를 봅니다.
4. [enhance-or-bust README](https://github.com/trisakion0500/enhance-or-bust#readme)에서 연동의 중심인 게임서버를 봅니다.
5. [podium-de 설계 문서](https://github.com/trisakion0500/podium-de/blob/HEAD/docs/01_DESIGN.md)와 [결정 기록](https://github.com/trisakion0500/podium-de/blob/HEAD/docs/02_DECISIONS.md)에서 설계와 그 이유를 봅니다.
