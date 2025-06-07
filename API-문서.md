이 문서는 방탈출 예약 API의 구현 방법을 소개합니다.

# 인증
## 로그인
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|POST|`/login`|-|

로그인을 위한 API입니다. 이메일, 패스워드와 함께 파라미터를 JSON 형태로 담아 요청하면 응답 본문으로 JSON 객체에 로그인 완료 메시지를 응답합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|email|String|유저의 이메일|O|
|password|String|유저의 비밀번호|O|

### 응답
#### Header
|이름|설명|
|---|---|
|Set-Cookie|`Set-Cookie: token=...` 형식으로 토큰이 담겨 있습니다.|

#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@email.com",
    "password": "test"
  }'
```

#### 응답
```bash
HTTP/1.1 200
Set-Cookie: token=eyJh...
{
  "code":"ATS001",
  "message":"로그인에 성공했습니다."
}
```
---



## 유저 정보 확인
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/login/check`|USER, ADMIN|

로그인한 유저의 정보를 확인하는 API입니다. id와 함께 파라미터를 JSON 형태로 담아 요청하면 응답 본문으로 JSON 객체에 로그인 완료 메시지, 유저 정보를 응답합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|유저의 DB id|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|유저의 이름|

### 예제
#### 요청
```bash
curl -X GET http://${server_ip}:8080/login/check \
  -H "Content-Type: application/json" \
  -H "Cookie: token=eyJh..." \
  -d '{
    "id": 1
  }'
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"ATS003",
  "message":"로그인 상태를 확인했습니다.",
  "data": {
    "name": "test"
  }
}
```
---


## 로그아웃
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|POST|`/logout`|USER, ADMIN|

로그아웃 API입니다. 헤더로 토큰을 담아 요청하면 로그아웃 완료 메시지와 함께 응답합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/logout \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"ATS002",
  "message":"로그아웃에 성공했습니다."
}
```
---



# 유저
## 회원가입
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|POST|`/members`|-|

유저를 생성하기 위한 회원가입 API입니다. 이메일, 패스워드, 이름과 함께 파라미터를 JSON 형태로 담아 요청하면 응답 본문으로 JSON 객체에 회원가입 완료 메시지와 함께 만들어진 유저 데이터를 응답합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|email|String|유저의 이메일|O|
|password|String|유저의 비밀번호|O|
|name|String|유저의 이름|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|유저의 DB id|
|email|String|회원가입 시 입력한 이메일|
|name|String|회원가입 시 입력한 이름|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/members \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@email.com",
    "password": "test",
    "name": "test"
  }'
```

#### 응답
```bash
HTTP/1.1 201
{
  "code":"MBS001",
  "message":"회원가입에 성공했습니다.",
  "data":{
    "id":1,
    "email":"test@email.com",
    "name":"test"
  }
}
```
---


## 모든 멤버 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/admin/members`|ADMIN|

모든 유저를 조회하는 API입니다. 응답 본문으로 메시지와 함께 멤버 정보들이 담겨 응답됩니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 어드민임을 증명|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|유저의 DB id|
|email|String|유저의 이메일|
|name|String|유저의 이름|

### 예제
#### 요청
```bash
curl -X GET http://${server_ip}:8080/admin/members \
  -H "Cookie: token=eyJhb..."
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"MBS002",
  "message":"모든 회원을 조회하였습니다.",
  "data":[
    {"id":1,"email":"admin@email.com","name":"admin"},
    {"id":2,"email":"user1@email.com","name":"유저1"}.
    ...
  ]
}
```
---



# 예약 시간
## 생성
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|POST|`/times`|-|

예약 시간을 생성하는 API입니다. 요청 시 관련 정보와 함께 요청하면 생성합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|
|startAt|LocalTime|예약 시간|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|예약 시간의 DB id|
|startAt|LocalTime|예약 시간|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/times \
  -H "Content-Type: application/json" \
  -d '{
    "startAt": "15:00"
  }'
```

#### 응답
```bash
HTTP/1.1 201
{
  "code":"TS001",
  "message":"예약 시간이 등록되었습니다.",
  "data": {
    "id":1,
    "startAt":"15:00"
  }
}
```
---


## 모든 예약 시간 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/times`|-|

모든 예약 시간을 조회하는 API입니다.

### 요청
요청에 포함되는건 없습니다.

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|예약 시간의 DB id|
|startAt|LocalTime|예약 시간|

### 예제
#### 요청
```bash
curl -X GET http://${server_ip}:8080/times
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"TS002",
  "message":"모든 예약 시간을 조회했습니다.",
  "data": [
    {"id":1,"startAt":"10:00"},
    ...
  ]
}
```
---


## 예약 시간 삭제
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|DELETE|`/times/{id}`|-|

예약 시간을 삭제하는 API입니다.

### 요청
#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|예약 시간 id|O|

### 응답
응답에 포함되는건 없습니다.

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/times/1
```

#### 응답
```bash
HTTP/1.1 204
```
---


## 예약 가능 시간 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/times/available`|-|

예약 가능 시간을 조회하는 API 입니다.

### 요청
#### Query Parameter
|이름|타입|설명|필수|
|---|---|---|---|
|date|LocalDate|예약하고자 하는 날짜|O|
|themeId|Long|예약하고자 하는 테마 id|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|예약 시간의 DB id|
|startAt|LocalTime|예약 시간|
|isReserved|boolean|예약이 되어있는지 여부|

### 예제
#### 요청
```bash
curl -X GET http://${server_ip}:8080/times/available?date=2025-06-14&themeId=1
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"TS004",
  "message":"예약 가능한 시간을 조회했습니다.",
  "data":[
    {"id":1,"startAt":"10:00:00","isReserved":false},
    {"id":2,"startAt":"11:00:00","isReserved":false},
    ...
  ]
}
```
---



# 테마
## 테마 생성
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|POST|`/themes`|-|

테마를 생성하는 API입니다. 요청 시 관련 정보와 함께 요청하면 생성합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|name|String|테마 이름|O|
|description|String|테마 설명|O|
|thumbnail|String|테마 보여주는 썸네일|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|테마의 DB id|
|name|String|테마 이름|O|
|description|String|테마 설명|O|
|thumbnail|String|테마 보여주는 썸네일|O|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/themes \
  -H "Content-Type: application/json" \
  -d '{
    "name": "test",
    "description": "test",
    "thumbnail": "test"
  }'
```

#### 응답
```bash
HTTP/1.1 201
{
  "code":"TS001",
  "message":"테마를 생성하였습니다.",
  "data":{
    "id":3,
    "name":"test",
    "description":"test",
    "thumbnail":"test"
  }
}
```
---


## 모든 테마 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/themes`|-|

모든 테마를 조회하는 API입니다.

### 요청
아무 값도 필요하지 않습니다.

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|테마의 DB id|
|name|String|테마 이름|O|
|description|String|테마 설명|O|
|thumbnail|String|테마 보여주는 썸네일|O|

### 예제
#### 요청
```bash
curl http://${server_ip}:8080/themes
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"TS002",
  "message":"모든 테마를 조회했습니다.",
  "data":[
    {
      "id":1,
      "name":"레벨2 탈출",
      "description":"우테코 레벨2를 탈출하는 내용입니다.",
      "thumbnail":"https://example.com/image.jpg"
    },
    {
      "id":2,
      "name":"지하 감옥",
      "description":"깊은 감옥에서 탈출하라!",
      "thumbnail":"https://example.com/jail.jpg"
    }
  ]
}
```
---


## 테마 삭제
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|DELETE|`/themes/{id}`|-|

테마를 삭제하는 API입니다.

### 요청
#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|삭제하고자 하는 테마 id|O|

### 응답
응답에 포함되는건 없습니다.

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/themes/1
```

#### 응답
```bash
HTTP/1.1 204
```
---


## 인기 테마 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/themes/popular`|-|

인기 테마를 조회하는 API 입니다.

### 요청
요청에 포함되는건 없습니다.

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|테마의 DB id|
|name|String|테마 이름|O|
|description|String|테마 설명|O|
|thumbnail|String|테마 보여주는 썸네일|O|

### 예제
#### 요청
```bash
curl http://${server_ip}:8080/themes/popular
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"TS004",
  "message":"인기 테마를 조회했습니다.",
  "data":[
    {
      "id":1,
      "name":"레벨2 탈출",
      "description":"우테코 레벨2를 탈출하는 내용입니다.",
      "thumbnail":"https://example.com/image.jpg"
    },
    {
      "id":2,
      "name":"지하 감옥",
      "description":"깊은 감옥에서 탈출하라!",
      "thumbnail":"https://example.com/jail.jpg"
    }
  ]
}
```
---



# 예약 대기
## 생성
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|POST|`/reservations/waiting`|USER|

예약 대기를 생성할 수 있는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|date|LocalDate|예약 날짜|O|
|timeId|Long|예약 시간 id|O|
|themeId|Long|테마 id|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|대기된 예약의 id|
|member|MemberResponse|`id`, `email`, `name`이 담겨있는 응답 객체|
|date|LocalDate|예약의 날짜|
|time|ReservationTimeResponse|`id`, `startAt`이 담겨있는 응답 객체|
|theme|ThemeResponse|`id`, `name`, `description`, `thumbnail`이 담겨있는 응답 객체|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/reservations/waiting \
  -H "Content-Type: application/json" \
  -H "Cookie: token=eyJh..." \
  -d '{
    "date": "2025-06-09",
    "timeId": 2,
    "themeId": 1
  }'
```

#### 응답
```bash
HTTP/1.1 201
{
  "code":"RW001",
  "message":"대기열에 성공적으로 추가되었습니다.",
  "data": {
    "id":27,
    "member": {"id":2,"email":"user1@email.com","name":"유저1"},
    "date":"2025-06-14",
    "time":{"id":1,"startAt":"10:00"},
    "theme":{"id":1,"name":"레벨2 탈출","description":"우테코 레벨2를 탈출하는 내용입니다.","thumbnail":"https://example.com/image.jpg"}
  }
}
```
---


## 삭제
### 기본 정보(유저)
|메서드|URL|권한|
|----|---|---|
|DELETE|`/reservations/waiting/{id}`|USER|

예약 대기를 삭제할 수 있는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Path Parameter
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|대기 예약 id|O|

### 응답
응답에 포함되는건 없습니다.

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/reservations/waiting/{id} \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
HTTP/1.1 204
```
---

### 기본 정보(어드민)
|메서드|URL|권한|
|----|---|---|
|DELETE|`/admin/reservations/waitings/{id}`|ADMIN|

예약 대기를 삭제할 수 있는 API(어드민)입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Path Parameter
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|대기 예약 id|O|

### 응답
응답에 포함되는건 없습니다.

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/admin/reservations/waitings/{id} \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
HTTP/1.1 204
```
---


## 모든 대기 예약 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/admin/reservations/waitings`|ADMIN|

예약 대기를 모두 조회할 수 있는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|content|List<WaitingInfoResponse>|대기예약 응답이 보관되는 리스트|
|page|int|현재 페이지 넘버|
|size|int|한 페이지의 대기 예약 갯수|
|totalPages|int|전체 페이지 넘버|
|totalElements|int|전체 대기 예약의 개수|

#### WaitingInfoResponse
|이름|타입|설명|
|---|---|---|
|id|Long|대기된 예약의 id|
|member|MemberResponse|`id`, `email`, `name`이 담겨있는 응답 객체|
|date|LocalDate|예약의 날짜|
|time|ReservationTimeResponse|`id`, `startAt`이 담겨있는 응답 객체|
|theme|ThemeResponse|`id`, `name`, `description`, `thumbnail`이 담겨있는 응답 객체|

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/admin/reservations/waitings \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
{
  "code":"RW003",
  "message":"대기열을 성공적으로 조회하였습니다.",
  "data":{
    "content": [
      {
        "id":20,
        "name":"유저2",
        "theme":"레벨2 탈출",
        "date":"2025-05-22",
        "startAt":"11:00:00"
      },
      {
        "id":21,
        "name":"유저3",
        "theme":"레벨2 탈출",
        "date":"2025-05-22",
        "startAt":"11:00:00"
      },
      {
        "id":22,
        "name":"유저4",
        "theme":"레벨2 탈출",
        "date":"2025-05-22",
        "startAt":"11:00:00"
      },
      {
        "id":23,
        "name":"유저3",
        "theme":"지하 감옥",
        "date":"2025-05-16",
        "startAt":"12:00:00"
      },
      {
        "id":24,
        "name":"유저4",
        "theme":"지하 감옥",
        "date":"2025-05-15",
        "startAt":"11:00:00"
      },
      {
        "id":25,
        "name":"유저5",
        "theme":"레벨2 탈출",
        "date":"2025-05-14",
        "startAt":"10:00:00"
      }
    ],
    "page":0,
    "size":20,
    "totalPages":1,
    "totalElements":6
  }
}
```
---



# 예약
## 생성
### 기본 정보(유저)
|메서드|URL|권한|
|----|---|---|
|POST|`/reservations`|USER|

예약을 생성하는 API입니다. 요청 시 관련 정보와 함께 요청하면 생성합니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|date|LocalDate|예약하고자 하는 날짜|O|
|timeId|Long|예약하고자 하는 시간의 id|O|
|themeId|Long|예약하고자 하는 테마의 id|O|
|paymentKey|String|외부 PG사(토스)로부터 받은 paymentKey|O|
|orderId|String|서버에서 저장하는 결제 id|O|
|amount|Long|결제하고자 하는 총액|O|
|paymentType|String|결제 수단의 타입|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|예약의 id|
|member|MemberResponse|`id`, `email`, `name`이 담겨있는 응답 객체|
|date|LocalDate|예약의 날짜|
|time|ReservationTimeResponse|`id`, `startAt`이 담겨있는 응답 객체|
|theme|ThemeResponse|`id`, `name`, `description`, `thumbnail`이 담겨있는 응답 객체|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/reservations \
  -H "Content-Type: application/json" \
  -H "Cookie: token=eyJh..." \
  -d '{
    "date": "2025-06-15",
    "timeId": 1,
    "themeId": 1,
    "paymentKey": "test",
    "orderId": "test",
    "amount": 50000,
    "paymentType": "test"
  }'
```

#### 응답
```bash
HTTP/1.1 201
{
  "code":"RSS001",
  "message":"예약에 성공했습니다.",
  "data":{
    "id":1,
    "member":{
      "id":1,
      "email":"user2@email.com",
      "name":"유저2"
    },
    "date":"2025-06-15",
    "time":{
      "id":1,
      "startAt":"11:00"
    },
    "theme":{
      "id":1,
      "name":"레벨2 탈출",
      "description":"우테코 레벨2를 탈출하는 내용입니다.",
      "thumbnail":"https://example.com/image.jpg"
    }
  }
}
```
---


## 생성
### 기본 정보(어드민)
|메서드|URL|권한|
|----|---|---|
|POST|`/admin/reservations`|ADMIN|

예약을 생성하는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Content-Type|`Content-Type: application/json`으로 body가 json임을 명시|O|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Body
|이름|타입|설명|필수|
|---|---|---|---|
|date|LocalDate|예약하고자 하는 날짜|O|
|timeId|Long|예약하고자 하는 시간 id|O|
|themeId|Long|예약하고자 하는 테마 id|O|
|memberId|Long|예약하고자 하는 멤버 id|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|id|Long|예약의 id|
|member|MemberResponse|`id`, `email`, `name`이 담겨있는 응답 객체|
|date|LocalDate|예약의 날짜|
|time|ReservationTimeResponse|`id`, `startAt`이 담겨있는 응답 객체|
|theme|ThemeResponse|`id`, `name`, `description`, `thumbnail`이 담겨있는 응답 객체|

### 예제
#### 요청
```bash
curl -X POST http://${server_ip}:8080/admin/reservations \
  -H "Content-Type: application/json" \
  -H "Cookie: token=eyJh..." \
  -d '{
    "date": "2025-06-15",
    "timeId": 1,
    "themeId": 1,
    "memberId": 1
  }'
```

#### 응답
```bash
HTTP/1.1 201
{
  "code":"RSS001",
  "message":"예약에 성공했습니다.",
  "data":{
    "id":26,
    "member":{
      "id":1,
      "email":"admin@email.com",
      "name":"admin"
    },
    "date":"2025-06-15",
    "time":{
      "id":1,
      "startAt":"10:00"
    },
    "theme":{
      "id":1,
      "name":"레벨2 탈출",
      "description":"우테코 레벨2를 탈출하는 내용입니다.",
      "thumbnail":"https://example.com/image.jpg"
    }
  }
}
```
---


## 내 예약 조회
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/reservations/me`|USER|

유저 본인의 예약을 조회하는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 유저 토큰을 담아야 합니다.|O|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|필수|
|---|---|---|
|id|Long|예약의 id|
|theme|String|테마 이름|
|date|LocalDate|예약 날짜|
|time|LocalTime|예약 시간|
|status|String|예약의 상태|
|paymentInfo|MyPaymentInfo|`paymentKey`, `amount`가 포함된 응답 객체|

### 예제
#### 요청
```bash
curl -X GET http://${server_ip}:8080/reservations/me \
  -H "Cookie: token=eyJh..." 
```

#### 응답
```bash
HTTP/1.1 200
{
  "code":"RSS005",
  "message":"내 예약을 모두 조회하였습니다.",
  "data":[
    {
      "id":2,
      "theme":"지하 감옥",
      "date":"2025-05-07",
      "time":"12:00",
      "status":"예약",
      "paymentInfo":null
    },
    {
      "id":4,
      "theme":"지하 감옥",
      "date":"2025-05-05",
      "time":"11:00",
      "status":"예약",
      "paymentInfo":null
    }
  ]
}
```
---


## 삭제
### 기본 정보(유저)
|메서드|URL|권한|
|----|---|---|
|DELETE|`/reservations/{id}`|USER|

예약을 삭제할 수 있는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Path Parameter
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|예약 id|O|

### 응답
응답에 포함되는건 없습니다.

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/reservations/{id} \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
HTTP/1.1 204
```
---

### 기본 정보(어드민)
|메서드|URL|권한|
|----|---|---|
|DELETE|`/admin/reservations/{id}`|ADMIN|

예약을 삭제할 수 있는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Path Parameter
|이름|타입|설명|필수|
|---|---|---|---|
|id|Long|예약 id|O|

### 응답
응답에 포함되는건 없습니다.

### 예제
#### 요청
```bash
curl -X DELETE http://${server_ip}:8080/admin/reservations/{id} \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
HTTP/1.1 204
```
---


## 예약 검색
### 기본 정보
|메서드|URL|권한|
|----|---|---|
|GET|`/admin/reservations`|ADMIN|

예약 검색을 할 수 있는 API입니다.

### 요청
#### Header
|이름|설명|필수|
|---|---|---|
|Cookie|`Cookie: token=...` 형식으로 토큰을 담아야 합니다.|O|

#### Query Parameter
|이름|타입|설명|필수|
|---|---|---|---|
|themeId|Long|검색할 테마의 id|X|
|memberId|Long|검색할 멤버의 id|X|
|from|LocalDate|검색할 날짜 범위의 시작 날짜 (포함)|X|
|to|LocalDate|검색할 날짜 범위의 끝 날짜 (포함)|X|

### 응답
#### Body
|이름|타입|설명|
|---|---|---|
|code|String|서버의 응답 코드|
|message|String|메시지|
|data|Data[]|응답할 데이터가 있는 경우의 데이터|

#### Data
|이름|타입|설명|
|---|---|---|
|content|List<ReservationResponse>|예약 응답이 보관되는 리스트|
|page|int|현재 페이지 넘버|
|size|int|한 페이지의 대기 예약 갯수|
|totalPages|int|전체 페이지 넘버|
|totalElements|int|전체 대기 예약의 개수|

#### ReservationResponse
|이름|타입|설명|
|---|---|---|
|id|Long|예약의 id|
|member|MemberResponse|`id`, `email`, `name`이 담겨있는 응답 객체|
|date|LocalDate|예약의 날짜|
|time|ReservationTimeResponse|`id`, `startAt`이 담겨있는 응답 객체|
|theme|ThemeResponse|`id`, `name`, `description`, `thumbnail`이 담겨있는 응답 객체|

### 예제
#### 요청
```bash
curl -X GET http://${server_ip}:8080/admin/reservations?themeId=1&memberId=1&from=2025-05-01&to=2025-05-05 \
  -H "Cookie: token=eyJh..."
```

#### 응답
```bash
{
  "code":"RSS004",
  "message":"예약을 검색하였습니다.",
  "data":{
    "content":[
      {
        "id":7,
        "member":{
          "id":2,
          "email":"user1@email.com",
          "name":"유저1"
        },
        "date":"2025-05-02",
        "time":{
          "id":2,
          "startAt":"11:00"
        },
        "theme":{
          "id":1,
          "name":"레벨2 탈출",
          "description":"우테코 레벨2를 탈출하는 내용입니다.",
          "thumbnail":"https://example.com/image.jpg"
        }
      }
    ],
    "page":0,
    "size":20,
    "totalPages":1,
    "totalElements":1
  }
}
```
---