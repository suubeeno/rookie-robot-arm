<div align="center">

# 🦾 ROOKIE

### 한 번 보여주면 그대로 따라 하는 Task Recipe 로봇팔

사람이 블록을 한 번 배치해 보이면 그 순서와 상대 배치를 **Task Recipe**로 등록하고,<br/>
실행할 때마다 카메라로 블록 위치를 다시 인식해 **로봇팔이 같은 작업을 재현**하는 Physical AI 시스템

<br/>

![ROS2](https://img.shields.io/badge/ROS2_Humble-22314E?style=flat-square&logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![STM32](https://img.shields.io/badge/STM32_FreeRTOS-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![Jetson](https://img.shields.io/badge/Jetson_Orin_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
<br/>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

<br/>

**SSAFY 15기 특화 프로젝트** &nbsp;|&nbsp; 2026.08 – 2026.10 (7주) &nbsp;|&nbsp; 6인 팀 &nbsp;|&nbsp; 팀장 · PM · 프론트엔드

🏆 **우수 프로젝트 선정** &nbsp;·&nbsp; 🎪 **FLY ASIA 2026 부스 전시**

<br/>

<img src="./assets/cover.jpg" width="100%" alt="ROOKIE 표지">

<br/><br/>

<table>
  <tr>
    <td align="center" width="34%"><img src="./assets/booth.jpg" alt="FLY ASIA 부스"><br><sub>FLY ASIA 2026 부스 시연</sub></td>
    <td align="center" width="66%"><img src="./assets/real_arm.gif" alt="실제 로봇팔 동작"><br><sub>실제 로봇팔과 웹 대시보드</sub><br><br><img src="./assets/real_run.jpg" alt="레시피 실행"><br><sub>레시피 실행 중인 로봇팔</sub></td>
  </tr>
</table>

</div>

> [!NOTE]
> 교육 과정 정책상 소스 코드는 비공개 저장소에서 관리하고 있습니다.
> 이 저장소는 프로젝트 소개와 제가 맡은 부분의 기록을 담고 있으며, 면접에서 코드 설명과 시연이 가능합니다.

---

## 📑 목차

1. [프로젝트 소개](#-프로젝트-소개)
2. [담당 역할](#-담당-역할)
3. [시스템 아키텍처](#-시스템-아키텍처)
4. [PM: 요구사항 기준선과 일정 관리](#-pm-요구사항-기준선과-일정-관리)
5. [프론트엔드: 운영 화면과 통신](#-프론트엔드-운영-화면과-통신)
6. [FLY ASIA 2026 부스 운영](#-fly-asia-2026-부스-운영)

---

## 💡 프로젝트 소개

제조 현장의 작업을 로봇에게 가르치려면 보통 좌표를 일일이 입력하거나 오래 학습시켜야 합니다. ROOKIE는 **사람이 한 번 시범을 보이는 것**만으로 새 작업을 등록하는 것을 목표로 했습니다.

- **등록**: 사람이 기준 블록(Anchor)을 두고 블록을 1~6개 배치하면, 놓은 횟수만큼 Step이 생긴 Task Recipe가 만들어집니다.
- **실행**: 레시피를 고르면 카메라가 지금 블록의 종류와 x/y/yaw를 다시 인식하고, 로봇팔이 같은 순서와 상대 배치로 재현합니다.
- 레시피는 절대 좌표가 아니라 **블록 사이의 관계**를 저장하기 때문에 블록 위치가 바뀌어도 같은 레시피로 동작합니다.

여기서 One-shot은 모델을 한 번에 재학습한다는 뜻이 아니라, 미리 만들어둔 인식·동작 기능 위에 **새 작업을 한 번의 시범으로 등록한다**는 뜻입니다.

<p align="center">
  <img src="./assets/workflow.jpg" width="49%" alt="시범 등록 → Task Recipe → 로봇 실행">
  <img src="./assets/recipe.jpg" width="49%" alt="Task Recipe 예시">
</p>

| 한 번 보여주기 | 레시피로 등록 | 로봇팔이 재현 |
|:---:|:---:|:---:|
| <img src="./assets/concept_arm.gif" width="260"> | <img src="./assets/concept_teach.gif" width="260"> | <img src="./assets/concept_run.gif" width="260"> |

<sub>* 위 세 장면은 서비스 컨셉 영상입니다.</sub>

최종 시연에서 작업 등록 후 바로 로봇팔이 수행하는 전체 흐름을 보여줬고, 우수 프로젝트로 선정되어 FLY ASIA 2026에 부스로 전시했습니다.

---

## 🙋 담당 역할

**팀장 · PM · 프론트엔드**

- **PM**: 요구사항 명세서(SRS) 작성과 변경 관리, Jira 구조 설계, 일정 관리, 발표
- **프론트엔드**: 운영 웹의 REST·WebSocket 통신 계층, Mock 워크플로우, 오류·안전정지 처리 화면, E2E 테스트
- **전시**: FLY ASIA 2026 부스 운영과 관람객 대상 시연·설명

팀 구성: EMB/HW 3, AI 1, BE/Infra 1, 팀장·PM/FE 1(본인)

---

## 🧩 시스템 아키텍처

<p align="center">
  <img src="./assets/architecture.png" width="900" alt="ROOKIE 시스템 아키텍처">
</p>

| 계층 | 구성 |
|---|---|
| **Control / Edge** | STM32(NUCLEO-F446RE) FreeRTOS → PCA9685 PWM → 서보 6개 로봇팔, IMU·그리퍼 전류 센서 |
| **AI / Perception** | Jetson Orin Nano + RGB 카메라, 블록 인식·x/y/yaw 추정, ROS 2 기반 동작 통합, MQTT ↔ ROS 2 브리지 |
| **Web** | Mosquitto(MQTT) · Spring Boot · PostgreSQL · React 운영 화면 |

---

## 📋 PM: 요구사항 기준선과 일정 관리

### 요구사항 명세서(SRS) 작성

3주 개발 기간 동안 팀 전체가 같은 기준으로 개발·테스트·인수 판정을 하도록 SRS를 작성하고 관리했습니다.

| 구분 | 개수 | 영역 |
|---|---:|---|
| 기능 요구사항 (FR) | **85개** | 비전, 동작, 레시피, 실행, 통합, 백엔드, 프론트엔드, 장치, QA |
| 비기능 요구사항 (NFR) | **27개** | 성능, 신뢰성, 안전, 보안, 운영, 추적성 |

- **최종 MVP 범위를 한 문장으로 고정**: "블록 6개를 등록하고 6-Step 전체를 순차 수행한다." 일정이 밀리면 시연 범위를 줄이는 대신 부가 기능(UI 장식, 자동 재시도 고도화, Depth 기능)을 먼저 뺀다고 미리 정해뒀습니다.
- **변경 규칙**: 요구사항 ID는 재사용하지 않고 폐기 시 `RETIRED`로 남기기, MUST 요구사항 삭제나 MVP 범위 변경은 팀 전체 합의 필요
- **추적성**: 모든 Jira Story가 하나 이상의 요구사항 ID에 연결되도록 했습니다.

### Jira 구조 재설계

처음에는 Epic이 담당자별로 나뉘어 있어서 "시연 시나리오 중 어디까지 됐는지"가 보이지 않았습니다. Epic을 **시나리오 기반 5개**로 다시 짜고 요구사항을 모두 연결해, 기능 단위로 진행 상황을 볼 수 있게 했습니다.

---

## 🖥️ 프론트엔드: 운영 화면과 통신

로봇을 등록·실행·중단하고 결과를 확인하는 운영 웹에서 **통신 계층과 실행 흐름 처리**를 맡았습니다.

<table>
  <tr>
    <td align="center" width="50%"><img src="./assets/fe_recipes.png" alt="레시피 목록"><br><sub>레시피 목록</sub></td>
    <td align="center" width="50%"><img src="./assets/fe_history.png" alt="실행 이력"><br><sub>실행 이력 · Step별 진행</sub></td>
  </tr>
</table>

<sub>* Mock 모드로 띄운 화면입니다.</sub>

### 구현한 것

- **REST·WebSocket 통신 모듈**: 레시피 등록·저장·실행·중단 API, 실시간 실행 이벤트 수신. 중복·순서가 뒤바뀐 이벤트를 걸러내고, 연결이 끊기면 재연결 후 현재 상태를 다시 조회
- **Mock 워크플로우**: 백엔드와 로봇이 준비되기 전에도 화면 개발과 테스트가 가능하도록 실제와 같은 이벤트 흐름을 Mock으로 구현하고, 환경변수 하나로 실서버와 전환
- **오류 안내**: 정의된 오류 코드 14종마다 사용자 메시지와 복구 절차를 매핑해 모달로 표시
- **안전정지 처리**: 실행 중 안전정지나 서보 전원 OFF가 오면 즉시 중단 상태로 바꾸고, 이미 끝난 Step은 그대로 남기고, 이후 진행 이벤트와 새 실행 명령을 차단
- **실행 전 점검**: 장면 인식, 레시피, 캘리브레이션, IK 등 실행을 막는 조건을 화면에 사유와 함께 표시

### 검증

- Playwright E2E **30개** 통과, 6개 화면 크기에서 레이아웃 검사
- 레시피 Step 수 경계값(0·3·6·7개), 같은 요청 중복 방지, 오류 14종 주입, 안전정지 후 20초간 진행 이벤트 0건 확인
- 실서버 모드에서 실제 URL·메서드·본문이 API 명세와 맞는지 계약 테스트

---

## 🎪 FLY ASIA 2026 부스 운영

우수 프로젝트로 선정되어 FLY ASIA 2026에서 이틀간 부스를 운영했습니다.

- 2명이 상주하며 설명과 시연을 번갈아 맡았고, 비전공자에게는 **무엇을 하는 로봇인지**, 업계 관계자에게는 **어떻게 구현했는지** 위주로 설명을 바꿔서 진행했습니다.
- 부스에서는 카메라를 완전히 고정할 수 없어서 파지 위치가 조금씩 어긋났습니다. 그때마다 카메라를 다시 보정하며(1회 약 10분, 1~2시간마다) 이틀 동안 시연을 이어갔습니다.
