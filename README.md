# CoolRoute

서울 3D 건물 그림자를 분석해 **도보 경로의 그늘 비율과 걷기 좋은 시간**을 알려주는 3D 길찾기 서비스입니다.

## 주요 기능

- 서울 3D 건물과 지형, 시간대별 그림자 표시
- 챗봇에 말로 요청하는 도보 길찾기 (예: "당산역에서 영등포구청역까지")
- 경로의 거리, 소요 시간, 그늘 비율, 추천 이동 시간 안내
- 챗봇으로 장소 이동, 시간 이동(-9시간 ~ +9시간)
- 회원가입, 로그인

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Front-end | React, CesiumJS, Turf.js, SunCalc |
| Back-end | Java 17, Spring Boot, Spring Security, JWT, JPA |
| Database | PostgreSQL, PostGIS |
| 데이터 가공 | pg2b3dm (3D Tiles 생성) |
| AI · 외부 API | Gemini API(LLM), T맵 도보 API, VWorld API |

## 성능 최적화

| 항목 | 개선 내용 |
|---|---|
| 건물 표시 | WFS 반복 호출에서 PostGIS + 3D Tiles 방식으로 변경 |
| 그늘 계산 | 경로 150m 이내 건물만 조회하고 결과를 재사용 |
| 시계 렌더링 | 초 단위 갱신에서 분 단위 갱신으로 변경 |
| 그림자 | 직접 계산한 도형에서 Cesium 그림자 맵으로 변경 |

자세한 내용은 [CoolRoute 성능 최적화 정리](CoolRoute%20%EC%84%B1%EB%8A%A5%20%EC%B5%9C%EC%A0%81%ED%99%94%20%EC%A0%95%EB%A6%AC_%EC%B5%9C%EC%A2%85.md)에서 볼 수 있습니다.

## 화면

![서울 3D 건물과 그림자를 보여주는 CoolRoute 화면](docs/main.webp)
