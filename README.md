# php-sqlserver-redis-docker

PHP, SQLSERVER, REDIS docker 이미지 (thielmann 공용 PHP 베이스)

## 이미지 목록

| 폴더 | 태그 | PHP | DB 드라이버 | PHP 보안 지원 종료 |
|---|---|---|---|---|
| `8.2/` | `8.2.36-bookworm-v1` | 8.2.36 | sqlsrv / pdo_sqlsrv 5.11.1 | 2026-12-31 |
| `8.3/` | `8.3.37-bookworm-v1` | 8.3.37 | pdo_mysql, mysqli (**SQL Server 없음**) | 2027-12-31 |

저장소 이름과 달리 **8.3 부터는 SQL Server 구성을 넣지 않는다.** 운영 앱이 MySQL/MariaDB 로 이전됐기 때문이다.
SQL Server 가 필요하면 8.2 이미지를 쓴다.

## 사용 방법 — 불변 태그 + digest 로만 참조

```dockerfile
FROM thielmann/php-sqlserver-redis-docker:8.3.37-bookworm-v1@sha256:<digest>
```

- digest 는 게시한 GitHub Actions 실행의 요약(Summary)에 출력된다. 다음 명령으로도 확인할 수 있다.
  `docker buildx imagetools inspect thielmann/php-sqlserver-redis-docker:<태그>`
- **`latest` 는 더 이상 갱신하지 않는다.** 2023-12-04 빌드(PHP 8.2.13)에 고정된 채로 남는다.
  `latest` 를 쓰는 기존 저장소가 예고 없이 바뀌지 않게 하기 위함이며, 새 저장소는 쓰지 않는다.

## 태그 정책

- 태그는 `<계열>/VERSION` 파일 한 줄에서만 온다. 형식: `<PHP 버전>-<debian>-v<n>`
- 이미 게시된 태그는 덮어쓰지 않는다(워크플로가 빌드·게시를 건너뜀). 이미지를 바꾸려면 해당 계열의 `VERSION` 을 올린다.
  - PHP 패치: `8.3.37-bookworm-v1` -> `8.3.38-bookworm-v1` (`Dockerfile` 의 `FROM` digest 와 버전 검사도 함께 변경)
  - 같은 PHP 에서 구성만 변경: `-v1` -> `-v2`
- 한 계열의 `VERSION` 만 올리면 그 계열만 게시된다.
- PR 은 두 계열 모두 빌드 + 자체검사만 하고 push 하지 않는다.

## 공통 구성

- 기반: 공식 `php:<버전>-fpm-bookworm` (index digest 고정), linux/amd64
- 확장: pcntl, gd(freetype/jpeg), zip, intl, ftp(SSL), sodium, redis 6.0.2
- OS: nodejs 20.10.0, TZ=Asia/Seoul
- composer 2.6.5, opcache 미로드
- `session.upload_progress.enabled = 0` (CVE-2026-126714 / CVE-2026-115560 입력 경로 차단)
- 8.2 전용: msodbcsql18 18.3.2.1-1, mssql-tools18 18.2.1.1-1, unixodbc. `pdo_mysql` 은 없으므로 필요하면 `docker-php-ext-install pdo_mysql` 로 추가한다.

## 로컬 빌드

```
docker buildx build --platform linux/amd64 --load -t thielmann/php-sqlserver-redis-docker:local-8.3 8.3
```

## 업데이트 이력

- 2026. 12. 02. PHP 8.3.37 이미지 추가(`8.3.37-bookworm-v1`, SQL Server 구성 제거, pdo_mysql/mysqli 추가), 계열별 폴더(`8.2/`, `8.3/`)로 분리
- 2026. 11. 27. PHP 8.2.36 보안 릴리스 반영(`8.2.36-bookworm-v1`), 버전 고정, 불변 태그 정책 도입, `latest` 갱신 중단
- 2023. 11. 30. php 버전 업데이트, node 추가, sql server 설치 스크립트 수정, mcrypt 제거
