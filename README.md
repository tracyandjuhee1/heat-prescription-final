# 서울 폭염 사각지대 분석 · 내 손안의 폭염처방전 (최종본 백업)

스마트 도시분석 수업 기말 프로젝트의 최종 배포본을 보관하는 저장소입니다.

## 바로 보기 (배포 주소)

| 폴더 | 내용 | 주소 |
|---|---|---|
| `analysis/` | 분석 사이트 (v7 통합 · 12/13 최종 보완) | https://seoul-climate-blindspot-draft.tracyandjuhee1.workers.dev/ |
| `citizen-app/` | 시민용 앱 「내 손안의 폭염처방전」 | https://heat-prescription.tracyandjuhee1.workers.dev/ |

두 주소는 공개 사이트라 링크만 있으면 어느 컴퓨터나 휴대폰에서도 열립니다.

## 내 컴퓨터에서 실행하기

각 폴더는 빌드가 필요 없는 정적 사이트입니다. 파일을 데이터로 불러오기 때문에 `index.html`을 더블클릭하지 말고 간단한 서버로 여세요.

```bash
cd analysis        # 또는 cd citizen-app
python -m http.server 8000
```

그 다음 브라우저에서 http://localhost:8000 을 엽니다.

> 카카오 지도는 카카오 개발자 콘솔에 등록된 도메인에서만 뜹니다. 로컬에서 지도가 안 보이면 `http://localhost:8000`을 플랫폼(Web) 도메인에 추가하세요. 코드에 들어 있는 카카오 JavaScript 키는 도메인 제한이 걸린 공개용 키입니다.

## 폴더 구조

- `analysis/index.html` 분석 사이트 본체, `analysis/dong/` 행정동별 데이터, `analysis/lib/` Leaflet
- `citizen-app/index.html` 시민용 앱 본체, `citizen-app/data/data.js` 쉼터·공원 등 데이터, `citizen-app/data/net/` 그늘길 안내용 보행 네트워크 타일

## 참고

- 팀이 합의한 메인 사이트는 별도 저장소(`seoul-climate-blindspot`)에서 배포되며, 이 저장소는 그와 연결되어 있지 않습니다. 여기에 올려도 메인 사이트는 바뀌지 않습니다.

## 12/13 최종 보완

- 공무원 탭 맨 위 "진단 → 처방 추천" 카드: 진단 맞춤 처방을 1순위로 넣고, 체크로 넣었다 뺐다 하며 효과를 다시 계산. 진단과 효과가 어긋나면 이유와 다음 정책을 설명
- 공무원 탭 카카오맵 연동: 주소·건물 검색, 최적 위치·쉼터를 카카오맵·로드뷰로 현장 확인
- 시민 탭 공원 추천: 위성 지표면 온도(집 주변 대비)·식생 비율·공원 안 그늘·크기·거리로 순위
- 배경지도 CARTO 제거 (OpenStreetMap·위성만)
- 시민 앱: 카카오 지도가 안 뜨면 OpenStreetMap 지도로 자동 전환, 파일로 열면 안내 문구
- 그늘 가중치 1.163 = Melnikov 외 2022 (Scientific Reports) 보행자 실측 평균 (그늘 거리를 햇볕 거리의 0.86배로 느낌)
