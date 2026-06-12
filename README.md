# Rust 기반 터미널 에뮬레이터 개발 노트 (macOS / iOS)

> Rust로 작성 중인 터미널 에뮬레이터([`minimal-terminal-app`](https://github.com/yoophi/minimal-terminal-app))를
> macOS·iOS로 확장하는 과정에서 조사·검토한 내용을 정리한 문서.

## 목차

0. [기초: 터미널, VT100, xterm 이해하기](#0-기초-터미널-vt100-xterm-이해하기)
1. [iOS 터미널 에뮬레이터 아키텍처](#1-ios-터미널-에뮬레이터-아키텍처)
2. [Rust 코드 재사용 전략](#2-rust-코드-재사용-전략)
3. [Kitty 프로토콜](#3-kitty-프로토콜)
4. [minimal-terminal-app의 Kitty 프로토콜 리팩토링 전략](#4-minimal-terminal-app의-kitty-프로토콜-리팩토링-전략)
5. [xterm.js 코어 기능 범위](#5-xtermjs-코어-기능-범위)
6. [Mosh 프로토콜 지원](#6-mosh-프로토콜-지원)
7. [macOS / iOS 동시 빌드 모노레포 재구성](#7-macos--ios-동시-빌드-모노레포-재구성)
8. [후속 프로젝트 제안](#8-후속-프로젝트-제안)
9. [Tauri 웹뷰 + 네이티브 터미널 조합](#9-tauri-웹뷰--네이티브-터미널-조합)
10. [ChatGPT 교차 검토 (보완 관점)](#10-chatgpt-교차-검토-보완-관점)
11. [VT 적합성 테스트 전략과 라이선스 (vttest · esctest)](#11-vt-적합성-테스트-전략과-라이선스-vttest--esctest)
12. [주요 터미널 에뮬레이터 비교 (iTerm2 · kitty · WezTerm · Ghostty)](#12-주요-터미널-에뮬레이터-비교-iterm2--kitty--wezterm--ghostty)

> 본 문서는 두 출처를 종합한다. 1~9장은 Claude와의 논의를, 10장은 [ChatGPT 공유 대화](https://chatgpt.com/share/6a2bbf2f-3878-83ee-a183-e211edca69c1)에서 같은 주제를 다룬 내용 중 **고유하거나 보완적인 관점**을 정리한 것이다.

---

## 0. 기초: 터미널, VT100, xterm 이해하기

> 1장 이후의 모든 논의는 "VT100/xterm 이스케이프 시퀀스를 파싱하는 코어"를 전제로 한다.
> 이 장은 그 전제를 이루는 세 개념 — **터미널이란 무엇인가 → VT100 → xterm** — 을 순서대로 설명한다.

### 0.1 터미널이란 무엇인가

**터미널(terminal)** 은 원래 **컴퓨터(메인프레임)에 명령을 입력하고 결과를 출력받던 물리적 입출력 장치**다.
이름의 어원 그대로 중앙 컴퓨터에 연결된 회선의 "끝단(terminal point)"에 놓인 단말기다.

```mermaid
flowchart LR
    subgraph 1970년대
        T1["물리 터미널<br/>(VT100 등)<br/>화면+키보드"]
        T1 -- "시리얼 회선<br/>(RS-232, 바이트 스트림)" --- M["메인프레임 / 미니컴퓨터"]
    end
```

#### 진화 단계

1. **텔레타이프(Teletype, TTY)** — 터미널의 조상. 종이에 글자를 찍던 전동 타자기형 장치. 화면이 없어 출력이 종이에 인쇄됐다. 오늘날 유닉스의 `tty`, `/dev/tty*` 라는 이름이 여기서 유래했다.
2. **비디오 터미널(Video Terminal, VDT)** — CRT 화면을 가진 터미널. 종이 대신 화면에 글자를 표시하고 커서를 움직일 수 있게 되면서 "화면 제어"라는 개념이 생겼다. **DEC VT100**(1978)이 이 부류의 사실상 표준이 됐다(→ 0.2).
3. **터미널 에뮬레이터(Terminal Emulator)** — 물리 터미널이 사라진 뒤, **소프트웨어가 그 동작을 흉내 내는 프로그램.** macOS의 Terminal.app·iTerm2, 리눅스의 GNOME Terminal, Alacritty·kitty·WezTerm, 그리고 이 프로젝트의 `minimal-terminal-app`이 모두 여기에 속한다.

> **핵심**: 오늘날 우리가 "터미널"이라 부르는 것은 거의 전부 **터미널 에뮬레이터**다.
> 즉 옛 VT100 하드웨어가 시리얼 회선으로 받던 바이트 스트림을, 이제는 소프트웨어가 PTY를 통해 받아 화면에 그린다.

#### 터미널 에뮬레이터의 동작 모델

물리 터미널이 하던 일을 소프트웨어로 옮기면 세 부분으로 나뉜다.

```mermaid
flowchart LR
    Shell["셸/프로그램<br/>zsh · vim · htop"] -- "출력 바이트<br/>(글자 + 이스케이프 시퀀스)" --> Emu
    subgraph Emu["터미널 에뮬레이터"]
        direction TB
        P["파서<br/>이스케이프 시퀀스 해석"] --> G["화면 모델<br/>그리드·커서·스크롤백"] --> R["렌더러<br/>화면에 그리기"]
    end
    Emu -- "입력 바이트<br/>(키 입력 인코딩)" --> Shell
```

- **PTY (Pseudo-Terminal, 의사 터미널)** — 물리 시리얼 회선을 대체하는 OS 커널 메커니즘. 한쪽(master)은 터미널 에뮬레이터가, 다른 쪽(slave)은 셸이 잡고 양방향 바이트를 주고받는다. 셸은 자신이 진짜 터미널에 연결됐다고 믿는다.
  - `forkpty()`/`openpty()`가 이 PTY 쌍을 만든다.
  - ⚠️ **iOS는 샌드박스에서 `fork`/`exec` 및 임의 PTY 생성이 막혀 있다** → 1장의 핵심 제약이자 SSH/원격 PTY 설계의 이유.
- **터미널은 "무엇을 실행하는지" 모른다.** 그저 바이트 스트림을 해석해 화면을 갱신하고, 키 입력을 바이트로 인코딩해 돌려보낼 뿐이다. 이 **출력 바이트 안에 섞인 제어 명령의 문법이 곧 VT100/xterm 이스케이프 시퀀스**다(→ 0.3).

#### 자주 혼동되는 용어 정리

| 용어 | 의미 |
|------|------|
| **Terminal** | 입출력 단말 장치(또는 그 에뮬레이터). 화면+키보드+파서 |
| **Console** | 컴퓨터에 직접 붙은 주 터미널(예: 리눅스 가상 콘솔 `/dev/tty1`) |
| **Shell** | 터미널을 통해 사용자와 대화하는 **프로그램**(zsh·bash). 터미널과 별개 |
| **TTY** | 터미널을 가리키는 유닉스 장치 파일(`/dev/tty*`). 텔레타이프에서 유래 |
| **PTY** | 소프트웨어 터미널용 가상 TTY 쌍(master/slave) |
| **TERM** | 현재 터미널의 종류를 알려주는 환경변수(`xterm-256color` 등) → terminfo 조회 키 |

#### shell · PTY · terminal의 관계 — 비개발자를 위한 비유 🍽️

세 용어가 헷갈린다면 **식당**을 떠올리면 된다.

| 식당 | 컴퓨터 | 하는 일 |
|------|--------|---------|
| 🪑 **홀(손님 테이블)** | **터미널(Terminal)** | 손님이 앉아 **주문을 말하고**(키 입력) **나온 음식을 보는**(화면 출력) 공간. 손님과 직접 대면 |
| 🍳 **주방의 요리사** | **셸(Shell)** — zsh·bash | 주문을 받아 **실제 요리(명령 실행)** 를 함. 손님 얼굴은 보지 않음 |
| 🛎️ **서빙 창구(패스)** | **PTY** | 홀과 주방을 잇는 **통로**. 주문서를 주방으로 넘기고, 완성된 요리를 홀로 내보냄 |

```mermaid
flowchart LR
    Guest["🙂 사용자"] -- "주문 말하기<br/>(키 입력)" --> Hall
    Hall["🪑 터미널<br/>(홀 · 손님 테이블)"] -- "주문서" --> Pass
    Pass["🛎️ PTY<br/>(서빙 창구)"] -- "주문 전달" --> Kitchen
    Kitchen["🍳 셸<br/>(요리사 · zsh/bash)"] -- "완성된 요리" --> Pass
    Pass -- "음식 내보내기" --> Hall
    Hall -- "음식 보기<br/>(화면 출력)" --> Guest
```

**이 비유로 풀리는 것들:**

- **"터미널과 셸은 다른 거였어?"** — 그렇다. 홀(터미널)은 손님 응대 공간일 뿐, 요리(명령 실행)는 주방(셸)이 한다. 그래서 같은 홀에서 다른 요리사(zsh 대신 bash)를 쓸 수도 있고, 같은 요리사를 다른 홀(iTerm2 대신 VS Code 터미널)에서 부를 수도 있다.
- **"PTY가 왜 필요해?"** — 요리사는 손님과 직접 말하지 않는다. 둘 사이를 오가는 **창구(PTY)** 가 있어야 주문과 음식이 전달된다. 요리사는 "창구 너머에 진짜 손님이 있다"고만 알면 되고, 사실 그 자리에 사람이 아니라 프로그램(터미널 에뮬레이터)이 앉아 있어도 똑같이 일한다.
- **"iOS에선 왜 터미널이 어렵다고 해?"** — iOS라는 건물은 **규정상 자기 주방(셸 실행)을 못 차린다**(1장의 `fork`/`exec` 제약). 그래서 홀(터미널 UI)만 만들고, **요리는 멀리 있는 다른 식당(SSH 원격 서버)에 주문**하는 방식으로 우회한다. iOS 앱은 "좋은 홀 + 주문 전화기"이고, 실제 주방은 원격 서버에 있는 셈이다.
- **"그럼 이 프로젝트의 `terminal-core`는 어디야?"** — 홀에서 손님의 말을 알아듣고(입력 해석) 나온 음식을 보기 좋게 차려내는(화면 구성) **'홀 매니저'의 두뇌**다. 어느 건물(macOS·iOS)에 있든 일이 같아서, 그 두뇌만 떼어 공유한다(0.5·2장).

### 0.2 VT100과 VT 시리즈

**VT100** 은 DEC(Digital Equipment Corporation)가 **1978년** 출시한 비디오 터미널 하드웨어다.
기술적으로 가장 중요한 점은 **ANSI X3.64 / ECMA-48 이스케이프 시퀀스 표준을 채택**했다는 것이다.

- 그 이전 터미널들은 제조사마다 제어 코드가 제각각이었다(VT52도 자체 비표준 코드 사용).
- VT100이 표준 시퀀스를 쓰고 폭넓게 보급되면서, **"VT100 호환"이 곧 터미널의 사실상 표준**이 됐다.
- 그래서 40년이 지난 지금도 모든 터미널 에뮬레이터의 출발점은 "VT100 에뮬레이션"이다.

#### "VT100"은 제품명인가, 표준인가 — 둘 다다

VT100은 **원래 DEC가 만든 특정 하드웨어 제품의 모델명**(고유명사)이다. `VT`는 **V**ideo **T**erminal의 약자이고, `VT52 → VT100 → VT220 → VT320`은 DEC의 제품 라인업 명칭 체계다.
그런데 워낙 많이 팔리고 표준 시퀀스를 채택한 탓에, 단어의 쓰임이 **"그 기계가 정의한 제어 코드 규약"** 이라는 보통명사로 확장됐다.

| 맥락 | "VT100"의 의미 |
|------|----------------|
| 1978년 당시 | DEC의 **특정 비디오 터미널 제품** (베이지색 CRT 단말기, 고유명사) |
| 오늘날 | "VT100이 정의한 **이스케이프 시퀀스 동작 방식**" = 사실상 표준/프로토콜 (보통명사처럼) |

> 그래서 "이 터미널은 VT100을 에뮬레이션한다 / VT100 호환"이라는 말은 **1978년 그 기계를 흉내 낸다는 뜻이 아니라, 그 기계가 쓰던 제어 코드 규약을 따른다**는 의미다.
> 마치 제품명 **제록스(Xerox)** 가 "복사하다"의 대명사가 된 것과 같은 경로다.
> 이 "제품명 → 표준의 대명사" 패턴은 터미널 세계에서 반복된다 — **xterm**도 원래 X Window System용 특정 프로그램 이름이었지만 지금은 `TERM=xterm-256color`처럼 사실상 확장 표준을 가리킨다(→ [0.4](#04-xterm)).

#### VT100이 제공한 핵심 기능

| 기능 | 예시 시퀀스 | 설명 |
|------|------------|------|
| 커서 이동 | `ESC [ 2 ; 5 H` | 2행 5열로 이동 |
| 커서 상대 이동 | `ESC [ A/B/C/D` | 위/아래/오른쪽/왼쪽 |
| 화면 지우기 | `ESC [ 2 J` | 전체 화면 클리어 |
| 줄 지우기 | `ESC [ K` | 커서부터 줄 끝까지 |
| 텍스트 속성(SGR) | `ESC [ 1 ; 31 m` | 굵게 + 빨간색 |
| 스크롤 영역 | `ESC [ 5 ; 20 r` | 5~20행만 스크롤(DECSTBM) |
| 80/132 컬럼 전환 | `ESC [ ? 3 h` | 화면 너비 모드 |

#### VT 시리즈의 진화

```mermaid
flowchart LR
    VT52["VT52<br/>(1975)<br/>비표준 코드"] --> VT100["VT100<br/>(1978)<br/>ANSI/ECMA-48 채택 ★"]
    VT100 --> VT220["VT220<br/>(1983)<br/>8비트 C1 · 추가 펑션키"]
    VT220 --> VT320["VT320 / VT420<br/>(1987~)<br/>다중 세션 등"]
    VT220 -.에뮬레이션 기준.-> X["xterm<br/>(VT100/VT220 + 확장)"]
```

- **VT220**이 두 번째로 중요하다. 8비트 C1 제어 코드, DEC 특수 키(F-keys, Home/End 등) 인코딩이 추가됐고, 오늘날 `TERM=vt220`/`xterm`이 흉내 내는 키 인코딩의 상당수가 여기서 비롯됐다.
- 현대 터미널은 보통 **VT100 + VT220 + 일부 VT320 기능**을 에뮬레이션 기준선으로 삼고, 그 위에 xterm 확장을 얹는다.

### 0.3 ANSI 이스케이프 시퀀스 구조

VT100/xterm이 주고받는 바이트 스트림은 **일반 텍스트 + 이스케이프 시퀀스**가 섞여 있다.
이스케이프 시퀀스는 `ESC`(0x1B)로 시작하는 "제어 명령"이며, 종류에 따라 도입부(introducer)가 다르다.

```mermaid
flowchart TD
    B["입력 바이트 1개"] --> C0{"제어 코드?"}
    C0 -- "C0 (0x00~0x1F)<br/>예: CR, LF, TAB, BEL" --> EXEC["즉시 실행"]
    C0 -- "ESC (0x1B)" --> INTRO{"다음 바이트<br/>= 도입부"}
    C0 -- "그 외" --> PRINT["글자로 출력"]
    INTRO -- "[" --> CSI["CSI<br/>커서·SGR·모드 등<br/>대부분의 제어"]
    INTRO -- "]" --> OSC["OSC<br/>타이틀·색상·클립보드(52)·하이퍼링크(8)"]
    INTRO -- "P" --> DCS["DCS<br/>Sixel·DECRQSS 등"]
    INTRO -- "_ / ^ / X" --> APC["APC / PM / SOS<br/>kitty graphics는 APC"]
    INTRO -- "단일 문자" --> ESCSEQ["ESC 시퀀스<br/>예: ESC c (리셋)"]
```

#### 시퀀스 분류

| 분류 | 약자 | 시작 | 용도 | 본 문서 관련 |
|------|------|------|------|------|
| **C0 control** | — | `0x00`~`0x1F` | CR/LF/TAB/BEL 등 단일 제어 문자 | |
| **CSI** | Control Sequence Introducer | `ESC [` | 커서 이동, SGR(색/스타일), DEC private mode, 마우스 등 **대부분의 제어** | Kitty Keyboard도 `CSI u` 확장(3·4장) |
| **OSC** | Operating System Command | `ESC ]` | 창 제목, 색상 팔레트, **클립보드(OSC 52)**, **하이퍼링크(OSC 8)**, 셸 통합(OSC 633) | 5장 |
| **DCS** | Device Control String | `ESC P` | Sixel 이미지, DECRQSS 등 | |
| **APC / PM / SOS** | Application Program Command 등 | `ESC _` / `ESC ^` / `ESC X` | 애플리케이션 정의 데이터 | **kitty graphics는 APC**(3·4장), xterm.js·vte는 APC 미지원(5장) |

#### 시퀀스 해부 — `ESC [ 1 ; 31 m`

```mermaid
flowchart LR
    ESC["ESC (0x1B)<br/>이스케이프 시작"] --> BR["[ <br/>CSI 도입부"] --> P["1 ; 31<br/>파라미터<br/>(굵게; 빨강)"] --> F["m<br/>최종 바이트<br/>= SGR 명령"]
```

- `ESC [` → CSI 시작
- `1 ; 31` → 세미콜론으로 구분된 파라미터(`1`=굵게, `31`=전경 빨강)
- `m` → 최종 바이트(final byte). 이 글자가 명령의 종류(`m`=SGR, `H`=커서 이동, `J`=화면 지우기 …)를 결정

> 이 "도입부 → 파라미터 → 최종 바이트" 문법을 상태 기계로 해석하는 것이 파서의 핵심이다(→ 0.5).

### 0.4 xterm

**xterm** 은 1984년 X Window System(리눅스/유닉스 GUI)을 위해 만들어진 터미널 에뮬레이터 프로그램이다.
VT100/VT220을 에뮬레이션하면서 **수십 년에 걸쳐 독자적 확장을 축적**했고, 그 확장들이 워낙 널리 쓰여 **VT100 이후 "사실상의 확장 표준"** 이 됐다.

#### xterm이 VT100/VT220 위에 더한 주요 확장

| 확장 | 설명 |
|------|------|
| **256 색상** | `ESC [ 38 ; 5 ; N m` — `TERM=xterm-256color`의 근거 |
| **트루컬러(24bit)** | `ESC [ 38 ; 2 ; R ; G ; B m` — 1600만 색 |
| **마우스 트래킹** | X10/normal/button/any-event + SGR·UTF-8 인코딩(클릭·드래그·휠) |
| **Alternate Screen** | vim·less·tmux가 쓰는 별도 화면 버퍼(`ESC [ ? 1049 h`) — 종료 시 원래 화면 복원 |
| **Bracketed Paste** | `ESC [ ? 2004 h` — 붙여넣기 텍스트를 마커로 감싸 명령 자동 실행 방지 |
| **창 제목 설정** | OSC로 터미널 탭/창 제목 변경 |
| **DEC private modes** | `ESC [ ? N h/l` 계열 — autowrap, origin mode, 커서 표시 등 다수 |

#### "사실상 표준"으로서의 xterm

- 환경변수 **`TERM=xterm` / `xterm-256color`** 가 가장 보편적인 기본값이다. 프로그램들은 이 값을 보고 **terminfo** 데이터베이스(`/usr/share/terminfo`)에서 "이 터미널이 어떤 시퀀스를 지원하는가"를 조회한다.
- 즉 새 터미널 에뮬레이터를 만들 때 `TERM=xterm-256color`로 광고하면, 기존 수많은 프로그램이 별도 설정 없이 동작한다.
  > 그래서 4장·10장에서 **"`TERM=kitty`로 바꾸지 말 것"** 이라고 강조한다 — 미구현 기능까지 광고하게 되기 때문.
- kitty·WezTerm·Alacritty 같은 현대 터미널도 **"xterm 호환 + 자체 확장(kitty 프로토콜 등)"** 구조다. 이 프로젝트의 방향도 동일하다: **xterm 호환 코어 + Kitty 확장**(4장·10.3 참조).

```mermaid
flowchart LR
    ANSI["ANSI X3.64 / ECMA-48<br/>(이스케이프 시퀀스 표준)"] --> VT100
    VT100["VT100/VT220<br/>(하드웨어 기준선)"] --> XTERM["xterm<br/>(확장 사실상 표준)"]
    XTERM --> MODERN["현대 터미널<br/>kitty · WezTerm · Alacritty · Ghostty"]
    XTERM --> MTA["minimal-terminal-app<br/>(xterm 호환 + Kitty 확장)"]
    MODERN -. Kitty 프로토콜 등 .-> EXT["모던 확장<br/>(Graphics · Keyboard · ...)"]
    MTA -.-> EXT
```

### 0.5 터미널 에뮬레이터가 실제로 구현해야 하는 것

터미널 코어(`terminal-core`)의 본질은 **바이트 스트림을 해석하는 상태 기계(state machine)** 다.
사실상의 참조 구현은 **Paul Williams의 VT500-series 파서 상태도**이며, Rust의 **`vte` 크레이트**가 이를 구현한다(이 프로젝트가 사용 중).

```mermaid
stateDiagram-v2
    [*] --> Ground
    Ground --> Ground: 출력 가능 문자 → 화면에 print
    Ground --> Escape: ESC(0x1B)
    Escape --> CsiEntry: '['
    Escape --> OscString: ']'
    Escape --> Ground: 단일 문자 시퀀스 처리
    CsiEntry --> CsiParam: 파라미터 숫자/';'
    CsiParam --> CsiParam: 파라미터 누적
    CsiParam --> Ground: 최종 바이트 → 명령 실행
    CsiEntry --> Ground: 최종 바이트 → 명령 실행
    OscString --> OscString: 문자열 누적
    OscString --> Ground: BEL 또는 ST(ESC \\)
```

코어가 책임지는 것 / 책임지지 않는 것:

| 코어가 하는 일 (플랫폼 무관, Rust) | 코어가 하지 않는 일 (어댑터·플랫폼) |
|------------------------------------|-------------------------------------|
| 이스케이프 시퀀스 파싱(상태 기계) | PTY/SSH/세션 연결(1·6·7장) |
| 그리드·커서·스크롤백·SGR 상태 관리 | 화면 렌더링(Metal/CoreText) |
| 키 입력 → 바이트 인코딩(legacy/kitty, 4장) | 키보드/IME 이벤트 수집 |
| DSR/DA/쿼리 응답 바이트 생성 | 클립보드·창 관리 |

> 이 분리가 곧 1~10장 전체를 관통하는 설계 원칙이다: **"VT100/xterm 상태 머신은 순수 Rust 코어, 나머지는 플랫폼 어댑터."**
> xterm.js의 `@xterm/headless`(5장)나 `alacritty_terminal`(2장)이 같은 경계로 코어만 떼어내는 것과 동일한 발상이다.

---

## 1. iOS 터미널 에뮬레이터 아키텍처

> "터미널이란 무엇인가"는 [0.1](#01-터미널이란-무엇인가)에서 다뤘다. 요약하면 터미널(에뮬레이터)은
> **셸이 PTY로 보내는 바이트 스트림을 해석해 화면에 그리고, 키 입력을 바이트로 인코딩해 돌려보내는 프로그램**이다.
> 이 장은 그 터미널을 **iOS에서 만들 때** 무엇이 달라지는지를 다룬다.

### iOS 터미널 에뮬레이터는 실제로 어떻게 동작하나

macOS 터미널은 **자기 컴퓨터 안에서** 셸을 띄운다(로컬 PTY). iOS 터미널은 그게 막혀 있어(아래 제약 참조), **셸을 자기 안에 두지 못하고 보통 원격 서버에 둔다.** 흐름으로 보면:

```mermaid
flowchart LR
    subgraph iPhone["📱 iOS 앱 (터미널 에뮬레이터)"]
        UI["UI · 입력<br/>소프트키보드 · 액세서리 바"]
        Core["terminal-core<br/>VT100/xterm 파서 · 그리드"]
        Net["SSH/Mosh 클라이언트"]
        UI --> Core
        Core <--> Net
    end
    Net == "암호화된 네트워크<br/>(Wi-Fi/LTE)" ==> Server
    subgraph Server["☁️ 원격 서버 (Linux/macOS)"]
        RemotePTY["PTY (forkpty)"]
        Shell["실제 셸 zsh/bash · vim · htop"]
        RemotePTY <--> Shell
    end
    Net -. "키 입력 바이트" .-> RemotePTY
    RemotePTY -. "출력 바이트(이스케이프 시퀀스)" .-> Net
```

즉 iOS 터미널이 하는 일은 ① 키 입력을 바이트로 인코딩해 SSH로 원격에 보내고, ② 원격 셸이 PTY로 뱉은 출력 바이트를 받아 `terminal-core`로 파싱하고, ③ 그 화면 상태를 iOS 화면에 그리는 것이다. **"화면을 그리고 입력을 인코딩하는" 터미널의 본질은 같지만, "셸을 어디서 실행하는가"가 다르다.**

### 핵심 제약

iOS 샌드박스에서는 **`fork`/`exec`로 임의 프로세스를 실행할 수 없다.**
따라서 "터미널에 **무엇을 연결하느냐**"가 전체 아키텍처를 결정한다.

### iOS vs macOS 터미널 에뮬레이터 — 무엇이 다른가

같은 `terminal-core`를 쓰더라도, 그 코어를 둘러싼 환경이 플랫폼마다 다르다.

| 항목 | macOS 터미널 | iOS 터미널 |
|------|-------------|-----------|
| **셸 실행 위치** | **로컬** — 자기 안에서 `/bin/zsh` 등을 `fork`/`exec` | **원격(또는 샌드박스 내장)** — 로컬 임의 프로세스 실행 불가 |
| **세션 백엔드** | 로컬 PTY가 기본, SSH/Mosh는 선택 | **SSH/Mosh/WebSocket PTY가 기본**, 로컬은 샌드박스 명령 정도 |
| **UI 프레임워크** | AppKit(`NSView`/`NSWindow`) | UIKit/SwiftUI(`UIView`) |
| **키 입력** | 물리 키보드가 기본, 풍부한 modifier 이벤트 | **소프트 키보드 + 액세서리 바**(Ctrl·Esc·화살표 직접 제공), 외장 키보드는 `pressesBegan` |
| **텍스트 입력/IME** | `NSTextInputClient` | `UITextInput` (조합 처리 경로가 다름) |
| **화면/레이아웃** | 리사이즈 자유로운 창, 큰 화면 | 고정 화면·세이프에어리어·소프트키보드가 화면 절반 차지 |
| **렌더러** | AppKit + CoreText/Metal | UIKit + CoreText/Metal (CAMetalLayer 공유 가능) |
| **배포/정책** | 비교적 자유(노터라이즈) | **App Store 심사** — 샌드박스·GPL(예: mosh C++) 라이선스가 더 첨예(6·7장) |
| **공유 가능한 부분** | `terminal-core`, 키 인코딩, SSH 백엔드(러스트), 렌더 스냅샷 | ← **동일하게 재사용**(2·7장의 핵심 동기) |

> 한 줄 요약: **macOS는 "내 컴퓨터의 셸을 보여주는 창", iOS는 "원격 셸에 연결하는 고품질 단말"이다.**
> 달라지는 것은 *세션 백엔드 · UI 프레임워크 · 입력/IME 경로 · 배포 정책*이고, **VT100/xterm을 해석하는 코어는 그대로 공유**된다. 그래서 7장의 모노레포 전략이 성립한다.

### 4계층 구성

### 4계층 구성

```mermaid
flowchart TD
    A["터미널 코어<br/>VT100/xterm 이스케이프 파싱<br/>그리드 상태 · 스크롤백"] --> B["렌더러<br/>Metal(고성능) 또는 CoreText/UIKit(간단)"]
    B --> C["입력 처리<br/>소프트 키보드 · 액세서리 바 · 하드웨어 키보드"]
    C --> D["세션 백엔드<br/>SSH/Mosh · 로컬 내장 · 에뮬레이션"]
    A -.Rust 재사용 포인트.-> A
```

| 계층 | 역할 | 비고 |
|------|------|------|
| **터미널 코어** | VT100/xterm 이스케이프 시퀀스 파싱, 그리드(셀·색상·스크롤백) 관리 | **Rust 재사용의 핵심 지점** |
| **렌더러** | 글리프 렌더링 | 60fps 스크롤 목표 시 Metal(글리프 아틀라스, Alacritty 방식) 권장 / 간단하게는 CoreText·UIKit |
| **입력 처리** | 소프트 키보드 + 액세서리 바(Ctrl·Esc·화살표), 하드웨어 키보드(`pressesBegan`) | |
| **세션 백엔드** | 터미널에 연결할 대상 | 아래 3가지 선택지 |

### 세션 백엔드 선택지

```mermaid
flowchart LR
    SB[세션 백엔드] --> S1["SSH/Mosh 클라이언트<br/>(Blink, Termius 방식)"]
    SB --> S2["로컬 명령 내장<br/>(a-Shell 방식)"]
    SB --> S3["에뮬레이션<br/>(iSH 방식)"]
    S1 -.->|난이도| L1["가장 현실적 ✅"]
    S2 -.->|난이도| L2["명령어를 프레임워크로<br/>컴파일해 in-process 실행"]
    S3 -.->|난이도| L3["x86 usermode 에뮬레이터로<br/>Alpine Linux 실행 · 난이도 최상"]
```

- **SSH/Mosh 클라이언트** — Blink·Termius 방식. **가장 현실적인 선택.**
- **로컬 명령 내장** — a-Shell 방식. 명령어들을 프레임워크로 컴파일하여 in-process 실행.
- **에뮬레이션** — iSH 방식. x86 usermode 에뮬레이터로 Alpine Linux 실행. **난이도 최상.**

---

## 2. Rust 코드 재사용 전략

### 2.0 기초: FFI와 UniFFI 이해하기

이 장과 7·10장의 "Rust 코어를 Swift 앱에서 쓴다"는 전략은 전부 **FFI** 위에 선다. 먼저 그 개념을 정리한다.

#### FFI(Foreign Function Interface)란

**FFI** 는 **한 언어로 작성된 코드가 다른 언어로 작성된 함수를 직접 호출하는 메커니즘**이다("외부 함수 인터페이스").
여기서는 **Swift(앱 UI) ↔ Rust(`terminal-core`)** 를 잇는 다리다.

```mermaid
flowchart LR
    Swift["Swift / UIKit·AppKit<br/>(앱 UI · 입력 · 렌더)"] -- "함수 호출<br/>feed_bytes(), snapshot()" --> ABI["C ABI 경계<br/>(공통 호출 규약)"]
    ABI -- "결과 / 콜백" --> Swift
    ABI --> Rust["Rust<br/>terminal-core<br/>(파서 · 그리드 · 인코딩)"]
```

핵심은 **C ABI(Application Binary Interface)** 다. Swift도 Rust도 서로의 내부 호출 규약·메모리 표현을 모르지만, **둘 다 C와는 대화할 수 있다.** 그래서 C를 "공용어"로 삼아 경계를 맞춘다.

- Rust 쪽: `#[no_mangle] extern "C"` 로 함수를 C 규약으로 노출(이름 맹글링 비활성화 + C 호출 규약).
- 컴파일 산출물: `staticlib`(`.a`) 또는 `cdylib`(`.dylib`) → Apple에서는 여러 아키텍처를 **XCFramework**로 묶어 Xcode가 링크.
- 헤더: `cbindgen`이 Rust 시그니처에서 C 헤더(`.h`)를 자동 생성 → Swift가 이 헤더를 보고 호출.

```rust
// Rust: C ABI로 노출
#[no_mangle]
pub extern "C" fn terminal_feed_bytes(core: *mut TerminalCore, ptr: *const u8, len: usize) {
    // 포인터/길이를 받아 슬라이스로 해석 — 직접 다뤄야 하는 unsafe 경계
}
```

#### FFI의 어려운 점 (왜 도구가 필요한가)

C ABI는 **원시 타입(정수·포인터·길이)** 만 안전하게 오간다. 그 위의 모든 것은 수작업이다.

| 문제 | 내용 |
|------|------|
| **복합 타입** | `String`, `Vec<T>`, `enum`, `struct`를 C 경계로 직접 못 넘김 → 포인터+길이로 직렬화/복원 수작업 |
| **메모리 소유권** | 누가 할당하고 누가 해제하나? Rust가 준 포인터를 Swift가 함부로 free하면 크래시 |
| **수명(lifetime)** | Rust의 빌림 검사기가 FFI 경계 너머는 보장 못 함 → dangling pointer 위험 |
| **에러 처리** | Rust `Result`/`panic`은 C 경계를 넘을 수 없음(넘으면 UB) → 코드 값으로 변환 필요 |
| **양쪽 동기화** | Rust 시그니처가 바뀌면 Swift 호출부도 손으로 맞춰야 함 |

→ 이 수작업을 자동화하려고 나온 것이 **UniFFI**다.

#### UniFFI란

**UniFFI** 는 **Mozilla가 만든 Rust↔다언어 바인딩 자동 생성 도구**다(Firefox 모바일에서 Rust 코어를 Kotlin/Swift로 쓰려고 개발).

- Rust 코드에 인터페이스를 선언하면(절차적 매크로 `#[uniffi::export]` 또는 UDL 파일), **Swift/Kotlin/Python 바인딩 코드를 자동 생성**한다.
- 복합 타입(`String`·`enum`·`struct`·`Result`)의 직렬화, 메모리 관리, 에러 변환을 **UniFFI가 대신 처리** → 개발자는 C ABI의 unsafe 디테일을 직접 안 만져도 된다.

```mermaid
flowchart LR
    R["Rust 코어<br/>#[uniffi::export]<br/>또는 .udl"] --> UF["UniFFI<br/>(바인딩 생성기)"]
    UF --> SW["생성된 Swift 바인딩<br/>(타입 안전 · 자동 메모리 관리)"]
    UF --> KT["(선택) Kotlin"]
    UF --> PY["(선택) Python"]
    SW --> APP["iOS/macOS 앱이<br/>네이티브 Swift처럼 호출"]
```

```rust
// Rust: UniFFI로 노출 — String/Result를 그대로 쓸 수 있음
#[uniffi::export]
impl TerminalCore {
    pub fn commit_text(&self, text: String);                 // String 자동 변환
    pub fn create_session(&self, cfg: SessionConfig) -> Result<Session, TermError>;  // Result 자동 변환
}
```
```swift
// Swift: 생성된 바인딩을 네이티브처럼 호출 (포인터·해제 신경 안 씀)
let session = try core.createSession(cfg: config)
core.commitText(text: "안녕")
```

#### UniFFI vs 직접 C FFI — 언제 무엇을

UniFFI는 편하지만 호출마다 **직렬화 오버헤드**가 있다. 그래서 이 프로젝트는 **둘을 혼용**한다.

| | UniFFI | 직접 C FFI (`extern "C"` + `cbindgen`) |
|---|--------|------------------------------------------|
| 편의성 | 높음(자동 생성·타입 안전) | 낮음(수작업·unsafe) |
| 복합 타입 | 자동 처리 | 직접 직렬화 |
| 호출 오버헤드 | 있음(직렬화) | 최소(포인터/길이 그대로) |
| **적합 구간** | **제어부**: 세션 생성·설정 등 가끔 호출 | **핫패스**: 프레임당 호출되는 `feed_bytes`/`snapshot` |

> 결론(2장·7장 FFI 경계 설계와 직결): **제어부는 UniFFI로 편하게, 프레임당 호출되는 데이터 경로는 raw C FFI + 포인터/길이**로 오버헤드를 피한다.
> 그리고 **키 인코딩 같은 "결정 로직"을 Rust 코어 안에 두면**(4장 `KeyEncoder`) 그 로직이 FFI 경계 너머 양 플랫폼에서 그대로 공유된다.

### 빌드 파이프라인

`aarch64-apple-ios` 타겟으로 static library를 빌드하고 XCFramework로 묶어 Xcode에 링크한다.

```bash
rustup target add aarch64-apple-ios aarch64-apple-ios-sim
cargo build --release --target aarch64-apple-ios
xcodebuild -create-xcframework -library ... -headers ...
```

### FFI 바인딩 방식

| 방식 | 특징 | 사용처 |
|------|------|--------|
| **UniFFI** (Mozilla) | Swift 바인딩 자동 생성, 가장 편함 | 제어부(세션 생성·설정) |
| **직접 C FFI** | `#[no_mangle] extern "C"` + `cbindgen` | 성능 민감 구간(프레임당 호출) |

### 검증된 크레이트 (직접 구현 대신 고려)

- **`alacritty_terminal`** — 파서 + 그리드 상태가 분리되어 있어 임베딩에 유리
- **`vte`** — 파서만
- **wezterm의 `termwiz`** — APC·kitty 이미지 프로토콜 파싱 포함

### 추천 구성

```mermaid
flowchart LR
    subgraph Rust
        P[파싱/그리드/스크롤백 코어]
        SSH["SSH 백엔드<br/>russh / libssh2"]
    end
    subgraph Swift
        R[Metal 렌더러]
        U[UI]
    end
    P -- "더티 셀 영역<br/>+ 셀 데이터 스냅샷" --> R
    SSH --> P
```

- **Rust**: 파싱/그리드/스크롤백 코어 + `russh` 또는 `libssh2`로 SSH 백엔드까지
- **Swift**: Metal 렌더러와 UI만 담당
- **FFI 경계**: "더티 셀 영역 + 셀 데이터 스냅샷"을 넘기는 좁은 형태로 유지 → 호출 오버헤드 최소화

---

## 3. Kitty 프로토콜

Kitty protocol은 하나가 아니라 **여러 확장 프로토콜의 모음**이다.
xterm 프로토콜의 빈틈을 메우는 작고 비침투적인 확장을 목표로 하며,
구현 난이도를 낮춰 광범위한 채택을 유도하는 것이 설계 철학이다.

### 주요 확장

| 확장 | 설명 | 활성화 |
|------|------|--------|
| **Graphics Protocol** | 그리드 안에 래스터 이미지(PNG/JPEG/GIF)·애니메이션 직접 표시 | `APC` (`ESC _ G ... ESC \`) |
| **Keyboard Protocol** | 겹치는 이스케이프 코드, 키 release 미감지, Esc 모호성, modifier 제한 해결 | `CSI = flags ; mode u` |
| **Styled Underlines** | 색상/스타일 밑줄 (undercurl 등) | SGR 4:1~4:5, 58/59 |
| **Text Sizing** | 텍스트 사이징 | |

### Graphics Protocol

- Sixel·iTerm2 인라인 이미지보다 효율적이고 문서화가 잘 되어 있어 서드파티 도구가 널리 채택
- 이미지는 base64 청크로 이스케이프 시퀀스에 실어 전송, 대용량은 공유 메모리 사용
- 터미널이 디코딩 후 GPU 텍스처로 올려 텍스트 그리드와 합성
- 클라이언트 주도/터미널 주도 애니메이션, 프레임 델타 전송 지원

### Keyboard Protocol (실용적으로 더 중요)

- CSI u 인코딩 기반, opt-in 방식의 점진적 기능 향상(progressive enhancement)
- **Neovim, Helix, fish** 등이 이미 사용 중
- iOS에서 하드웨어 키보드 지원 시 특히 가치가 큼

### Rust에서의 활용 — 입장에 따라 다름

**(a) 터미널 에뮬레이터를 만드는 입장 (프로토콜 구현 측)**

- *Keyboard*: `alacritty_terminal`이 이미 kitty keyboard 모드 상태 관리를 포함 → 거의 공짜. 직접 구현해도 난이도 중간(키 이벤트 → CSI u 인코더만 추가).
- *Graphics*: 파싱은 `termwiz`가 APC·kitty 이미지 파싱 구현 → 참고/재사용 가능. **단, 파싱보다 렌더링 통합이 본체.** iTerm2/Sixel은 셀 단위로 이미지를 채우는 의미론이지만, kitty는 이미지를 **out-of-band 첨부물**로 z-order와 함께 추적 → Metal 렌더러에 별도 이미지 placement 레이어(z-order·알파 블렌딩·스크롤 동기화) 설계 필요. DoS 방지용 저장 쿼터(버퍼당 320MB), alt screen 전환 시 이미지 정리 규칙도 따라옴.

**(b) TUI 앱을 만드는 입장 (프로토콜 소비 측)**

- Graphics: `kitty-graphics-protocol`, `little-kitty`, `ratatui-image`
- Keyboard: `crossterm`(kitty keyboard flags 지원), `termina`(저수준 VT 확장)

### 권장 우선순위

> **Keyboard protocol을 먼저** — 구현 비용 대비 효과(Neovim/Helix 사용성)가 크고 렌더러를 건드리지 않음.
> **Graphics protocol은 2단계** — Metal 렌더러 안정화 후. 처음엔 `a=T`(transmit+display), PNG/RGBA direct 전송, 기본 placement만 지원하는 서브셋으로 시작해도 `icat`·`ranger` 등 상당수 도구가 동작.

---

## 4. minimal-terminal-app의 Kitty 프로토콜 리팩토링 전략

### 현 구조

`terminal-core`(vte 파서 + grid/cursor/scrollback) / `terminal-pty` / `terminal-renderer` / `terminal-app`(AppKit)로 분리된 **hexagonal 구조**. 이미 DSR·DA1/DA2·modified key encoding·SGR mouse·OSC 52·charset 구현 + replay fixture 기반 회귀 테스트 문화가 잡혀 있음.
→ kitty protocol은 "리팩토링"이라기보다 **기존 경계를 유지한 채 증분 확장** 가능.

### 단계별 전략

```mermaid
flowchart LR
    A["Phase A<br/>Keyboard Protocol<br/>(최우선·무손상)"] --> B["Phase B<br/>Styled Underlines<br/>(반나절)"]
    B --> C["Phase C<br/>Graphics Protocol<br/>(최대 작업·구조 영향)"]
    C --> D["Phase D<br/>Capability 광고 정리<br/>(TERM 전환)"]
```

### Phase A — Kitty Keyboard Protocol (최우선)

이미 modified function key encoding을 exhaustive하게 테스트해둔 자산이 그대로 재활용된다.

**`terminal-core` 변경**
- `state.rs`에 keyboard mode 스택 추가:
  - `CSI = flags ; mode u` (set), `CSI > flags u` (push), `CSI < n u` (pop), `CSI ? u` (query 응답)
  - **스택은 main/alt screen 버퍼별로 독립 유지** (vim이 alt screen에서 켜고 죽어도 main은 legacy 유지)
- flags는 bitflags 하나로: `disambiguate(1)`, `report events(2)`, `alternate keys(4)`, `report all keys(8)`, `associated text(16)`

**`terminal-app` 변경**
- `input.rs`의 키 인코딩을 `KeyEncoder` 경계로 분리 → `LegacyEncoder` / `KittyEncoder`. core가 노출하는 현재 flags를 읽어 선택. **이 단계의 유일한 진짜 리팩토링.**
- `KittyEncoder`: `CSI unicode-codepoint ; modifiers [: event-type] u` 인코딩, functional key 매핑 테이블, flag별 점진적 동작

**주의점 — 한국어 IME**
> "report all keys" 모드에서도 IME 조합 중 키는 인코딩하지 말고 **commit된 텍스트만 전송.** 기존 Phase 005 IME 테스트에 kitty 모드 케이스 추가.

**검증**: 기존 modifier matrix 테스트를 kitty 기대값으로 복제 + Neovim(`:checkhealth`) / Helix smoke + compatibility matrix 문서에 행 추가.

### Phase B — Styled Underlines (반나절)

- SGR `4:1`~`4:5`(undercurl 등)와 `58`/`59`(밑줄 색)
- 기존 SGR 파이프라인 + cell 구조 확장 + 렌더러 곡선 밑줄 드로잉
- kitty 생태계 도구가 capability 감지에 자주 사용 → 가성비 좋음

### Phase C — Graphics Protocol (가장 큰 작업)

**첫 관문 — 파서 이슈**: kitty graphics는 APC(`ESC _ G ... ESC \`) 기반인데, `vte`의 `Perform` trait는 APC dispatch 훅이 없거나 제한적. 선택지:
1. `vte` 포크/패치
2. `parser.rs` 앞단에 APC 인터셉트 레이어
3. `alacritty_terminal`의 처리 방식 차용

> 이미지 데이터가 base64 청크로 대량 유입 → `String` 누적 없이 **스트리밍 디코드** ("대량 출력 시 UI 블로킹 금지" 원칙).

**`terminal-core` 변경**
- `ImageStore` 신설: id/number 테이블, 저장 쿼터 기반 LRU 축출(버퍼당 320MB), alt screen 전환·reset 시 정리
- Placement: 그리드 행에 앵커링(스크롤 추적) + z-index. 이미지를 **cell이 아닌 out-of-band 컬렉션**으로 grid 옆에 두는 게 현 구조 보존에 유리.
- 응답 시퀀스(OK/EINVAL) — 기존 DSR/DA 응답 경로 재사용

**`terminal-renderer` 변경**: 렌더 스냅샷에 placement 목록 포함 → 텍스트 아래(z<0)/위 레이어 합성. "렌더러는 state 미변경" 원칙 유지 가능.

**서브셋 전략**: `a=T` + `f=100`(PNG) + `direct`(t=d) + 기본 placement만으로 시작 → `kitten icat` smoke가 1차 인수 기준. 애니메이션·shared memory·Unicode placeholder는 후순위.

### Phase D — Capability 광고 정리

> `TERM=xterm-kitty`로 **바꾸지 말 것** — terminfo가 미구현 기능까지 광고하게 됨.
> TERM은 현행 유지, keyboard query(`CSI ? u`)·graphics query 응답으로 **런타임 감지**에 의존.
> 전체 기능 완비 후 TERM 전환을 별도 phase로.

---

## 5. xterm.js 코어 기능 범위

xterm.js의 "코어" 철학: **VT 파서 + 버퍼 모델 + 렌더러까지가 코어, 그 외는 애드온.**

### 1) 파서/시퀀스 레벨

- 지원: C0(7bit), C1(8bit), CSI, DCS, OSC
- **APC·PM·SOS는 인식하지만 지원 안 함 — 조용히 무시, API 훅킹도 불가**
  - ⚠️ **kitty graphics protocol(APC 기반)을 xterm.js 코어 위에서 구현할 수 없는 이유**
- CSI/DCS/OSC/ESC는 parser hook으로 커스텀 시퀀스 등록 가능. C0/C1·PRINT 훅은 미노출.

### 2) 화면 상태/버퍼 모델

- 그리드, scrollback, alt screen, 스크롤 영역(DECSTBM), 탭스톱, 커서 상태/스타일
- SGR 최대 32개 파라미터 일괄 적용, 확장 색상 fg(38)/bg(48) + **underline 색(58)** → truecolor + styled underline(undercurl) 코어 내장
- DEC private modes: DECAWM, bracketed paste, origin mode, 마우스 트래킹(X10/normal/button/any-event + SGR/UTF-8)
- 6.0에서 **synchronized output(DEC mode 2026)** 추가 — 깜빡임 없는 TUI 렌더링

### 3) 텍스트/입력 처리

- CJK·이모지·IME 포함 풍부한 유니코드 지원(wide char 폭 계산), grapheme는 unicode addon으로 버전 선택
- 키보드: xterm legacy 인코딩 + modifyOtherKeys 계열
- **kitty keyboard protocol은 코어 미지원**

### 4) 렌더링

- DOM 렌더러 기본 + 선택적 WebGL GPU 가속
- **`@xterm/headless`** — DOM 없이 파서+버퍼만 제공 (≈ `terminal-core`에 해당하는 부분만 분리 사용 가능)

### 5) 코어 밖 (애드온)

- 이미지(Sixel + iTerm2 IIP), 링크 감지, serialize, search, ligatures, Unicode 버전 선택
- VS Code shell integration(OSC 633 — 명령 데코레이션, sticky scroll)도 커스텀 OSC로 구현된 사례

### 커버리지 현실

- terminfo.dev 매트릭스 기준 **73%(169/233)**, 테스트된 12개 터미널 중 11위
- 다만 **의도된 트레이드오프** — bash·vim·tmux 등 "실용 호환성"에 초점, kitty 확장 같은 모던 프로토콜은 보수적 채택

### minimal-terminal-app과의 비교

| xterm.js | minimal-terminal-app |
|----------|---------------------|
| 코어 ≈ `terminal-core` + `terminal-renderer` | |
| APC 의도적 차단 (kitty graphics 불가) | vte의 APC 한계라는 **같은 지점에서 같은 결정** 직면 |

> xterm.js가 어디까지를 코어로 보고 무엇을 애드온으로 밀어냈는지는 `terminal-core`의 API 경계 설계에 좋은 참고가 된다.

---

## 6. Mosh 프로토콜 지원

### 개념 정리

mosh는 kitty처럼 이스케이프 시퀀스 확장이 **아니라**, **PTY 바이트 스트림 자체를 대체하는 전송 계층 + 상태 동기화 프로토콜.**
→ 통합 지점이 파서가 아니라 `terminal-pty`의 `PtySession` 포트 쪽.

### 프로토콜 구조 (SSP, State Synchronization Protocol)

- 서버·클라이언트가 각자 현재 화면 상태 스냅샷 유지 → 클라이언트를 최신 서버 화면으로 효율 동기화
- UDP 위에서 동작, **AES-128 OCB3**로 데이터그램 암호화/인증
- 클라이언트→서버: 키 입력을 TCP 유사 의미론으로 동기화
- 서버→클라이언트: 화면 상태 객체 동기화(중간 프레임 skip 가능)
- 증가 시퀀스 번호 + 3초 heartbeat → IP 변경에도 로밍 자연스러움

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버
    C->>S: SSH 접속
    S->>S: mosh-server new 실행
    S-->>C: MOSH CONNECT <port> <key>
    C->>C: 응답 파싱, SSH 종료
    C<<->>S: UDP 직결 (SSP / AES-128-OCB3)
```

### 구현 선택지

```mermaid
flowchart TD
    M[Mosh 지원] --> O1["옵션 1: C++ 레퍼런스 임베딩<br/>(Blink Shell 방식)"]
    M --> O2["옵션 2: SSP를 Rust로 재구현"]
    O1 --> O1P["✅ 검증된 구현, 빠른 결과<br/>❌ GPLv3 라이선스, C++ 빌드체인"]
    O2 --> O2P["✅ 순수 Rust, App Store 친화<br/>❌ 생태계 빈약, C++ 소스가 곧 스펙"]
```

**옵션 1 — C++ 레퍼런스 임베딩**
- mosh 클라이언트(C++)를 static lib(`libmoshnetwork.a`)으로 빌드 → FFI 연결
- 핵심: mosh 클라이언트 출력은 결국 화면 갱신 이스케이프 스트림 → PTY output과 동일하게 `terminal-core` 파서에 흘려보내면 기존 파이프라인 그대로 작동
- ⚠️ **GPLv3** — 앱 전체 배포 라이선스에 영향(Blink가 GPL인 이유)

**옵션 2 — Rust 재구현**
- 생태계 빈약: 프로덕션급 클라이언트 라이브러리 없음, **C++ 소스가 곧 스펙**
- 재구현 범위:
  - 전송: UDP + AES-128-OCB3(`ocb3` 크레이트) + protobuf(`prost`) + 시퀀스/타임스탬프/RTT/heartbeat
  - statesync 객체 2종: `Transport<UserStream, Terminal::Complete>` — 송신은 `UserStream`(키 입력+resize), 수신은 화면 diff
  - **diff 적용 — 유리한 지점**: 서버가 보내는 화면 diff는 본질적으로 "이전 상태를 새 상태로 만드는 터미널 바이트 시퀀스" → **이미 보유한 `terminal-core`가 diff 적용 엔진 역할** 그대로 수행
  - 예측 엔진(선택): 로컬 에코 예측(즉시 표시 + 미확인 글자 밑줄). UX의 절반이지만 프로토콜 필수 아님 → 후순위 가능

### 아키텍처 통합

```
terminal-app
 └── SessionBackend (port)
      ├── LocalPtySession   (기존)
      └── MoshSession (신규)
           ├── SSH bootstrap (russh)
           ├── SSP transport (UDP/OCB3)
           └── output: 이스케이프 바이트 → terminal-core
```

- resize는 `TIOCSWINSZ` 대신 `UserStream` 이벤트로 전송하는 차이만 어댑터에서 흡수, **core/renderer 무변경**

### 제약

> - mosh는 **서버 화면 상태만 동기화 → scrollback이 프로토콜에 없음** (로컬에서 받은 내용만 축적, 재접속 시 화면만 복원)
> - mosh 자체 서버측 에뮬레이터를 거치므로 **kitty graphics 같은 패스스루 불가** → **Phase C(graphics)와 mosh 백엔드는 동시 성립 불가**, 호환성 매트릭스에 명시 권장

### 추천

라이선스가 허용되면(앱을 GPL로 배포 가능) **옵션 1로 빠르게 검증 → 장기적으로 옵션 2.**
순수 Rust로 가야 한다면 SSP 전송 계층부터 `mosh-server` 상대 패킷 레벨 상호운용 테스트가 첫 마일스톤.

---

## 7. macOS / iOS 동시 빌드 모노레포 재구성

현 구조의 강점(순수 Rust `terminal-core` + hexagonal 경계)을 활용하되,
iOS의 두 제약 — **fork/exec 불가, UIKit 텍스트 입력** — 을 경계 설계로 흡수.

### 핵심 결정 3가지

1. **세션 백엔드 분리**: iOS는 로컬 PTY 불가 → `terminal-pty`를 `terminal-session`으로 일반화 → `LocalPty`(macOS 전용) / `Ssh` / `Mosh` 어댑터
2. **UI 셸 언어**: iOS 셸은 **Swift**로(UITextInput/IME/키보드 액세서리를 Rust objc 바인딩으로 구현하는 비용이 큼), macOS는 기존 Rust 앱 당분간 유지 후 선택적 통합
3. **렌더러 공유 수준**: 장기 목표는 Rust 렌더러(`metal-rs`/`wgpu`)가 `CAMetalLayer`에 직접 그리고 Swift는 호스팅 뷰만 제공 → 렌더링 코드 100% 공유

### 제안 레이아웃

```
minimal-terminal-app/
├── crates/                      # Cargo workspace
│   ├── terminal-core/           # 무변경 (플랫폼 무관)
│   ├── terminal-session/        # 구 terminal-pty 일반화
│   │   └── src/{local_pty.rs(cfg macos), ssh.rs, mosh.rs}
│   ├── terminal-renderer/       # layout/glyph(무관) + metal 백엔드
│   ├── terminal-ffi/            # UniFFI + hot-path C FFI
│   └── terminal-app/            # 기존 macOS Rust 앱 (유지)
├── apple/
│   ├── MinimalTerminal.xcodeproj
│   ├── Shared/                  # Swift 공통 (SessionVM, 설정)
│   ├── macOS/                   # (선택, 후기 단계)
│   └── iOS/                     # UIKit 셸: UITextInput, 키 액세서리
├── scripts/
│   ├── build-xcframework.sh
│   └── (기존 스크립트 유지)
└── .github/workflows/ci.yml     # matrix 빌드
```

### Cargo 측 처리

- 타겟: `aarch64-apple-darwin`, `aarch64-apple-ios`, `aarch64-apple-ios-sim`
- 플랫폼 분기는 feature가 아니라 **`#[cfg(target_os)]` 우선**: `local_pty.rs`는 `#[cfg(target_os = "macos")]` → iOS 빌드에서 컴파일 자체 제외. SSH/mosh는 feature flag(`ssh`, `mosh`)로 양 플랫폼 공통.
- `terminal-ffi`는 `staticlib` crate-type → 타겟별 빌드 후 `xcodebuild -create-xcframework`로 묶음 → `build-xcframework.sh`로 자동화, Xcode build phase에서 호출

### FFI 경계 설계 (가장 중요한 결정)

**좁고 방향이 명확하게:**

| 방향 | 인터페이스 |
|------|-----------|
| **In** | `feed_bytes(&[u8])`(세션 출력), `key_event(KeyEvent)`, `commit_text(String)`(IME 커밋), `resize(rows, cols)` |
| **Out** | `take_snapshot()` → 더티 행 + 셀 데이터, 콜백(`write_to_session(bytes)` — DSR/DA/kitty query 응답 포함, `set_title`, `bell`, `clipboard_write`) |

- 제어부(세션 생성·설정)는 **UniFFI**, 프레임당 호출되는 snapshot/feed는 **raw C FFI + 포인터/길이**(UniFFI 직렬화 오버헤드 회피)
- **키 인코딩을 Rust 안에 두는 게 핵심 이점** — Phase A의 `KeyEncoder`(legacy/kitty)가 양 플랫폼 공유, Swift는 물리 키 이벤트 정규화만
- **IME 예외**: 한국어 조합은 반드시 네이티브(`NSTextInputClient`/`UITextInput`)에서, 커밋된 문자열만 core로. "조합 중 상태"는 셸 책임, "커밋 처리"는 core 책임

### 마이그레이션 페이즈

```mermaid
flowchart LR
    M1["M1<br/>workspace 재배치<br/>terminal-pty→session"] --> M2["M2<br/>terminal-ffi +<br/>XCFramework 파이프라인"]
    M2 --> M3["M3<br/>iOS 셸 MVP<br/>Swift + SSH"]
    M3 --> M4["M4<br/>렌더러 통합<br/>Rust Metal→CAMetalLayer"]
    M4 --> M5["M5<br/>CI matrix"]
```

| 페이즈 | 내용 | 인수 기준 |
|--------|------|-----------|
| **M1** | `terminal-pty` → `terminal-session` 리네임 + cfg 분기 | macOS 앱 빌드/smoke 무손상 (순수 이동, 위험 낮음) |
| **M2** | `terminal-ffi` + XCFramework 파이프라인 | 빈 iOS 앱이 core 링크해 `feed_bytes`→`snapshot` 왕복 헤드리스 테스트 통과 |
| **M3** | iOS 셸 MVP: Swift + SSH(russh를 Rust에 두면 세션 공유), CoreText 임시 렌더러 | vim/htop 동작. **기존 replay fixture를 iOS 시뮬레이터 테스트로 재사용** (fixture가 플랫폼 무관이라는 게 큰 자산) |
| **M4** | Rust Metal 렌더러를 `CAMetalLayer`에 연결, macOS 앱도 동일 렌더러 전환 | 이 시점에 macOS 셸 Swift 전환 여부 재평가 |
| **M5** | macOS 러너 1개: `cargo test`(호스트) → xcframework 빌드 → `xcodebuild` macOS/iOS 두 scheme | 기존 `run-compatibility-core.sh`는 호스트 단계 유지 |

### 주의할 함정

- iOS 시뮬레이터는 별도 타겟(`-sim`) → xcframework에 **둘 다 포함**해야 Xcode 개발 흐름이 매끄러움
- `terminal-app`(Rust AppKit)과 Swift 셸 공존 동안 **입력 처리 로직이 두 벌이 되지 않도록**, M2에서 키 인코딩·클립보드 정책 같은 "결정 로직"을 먼저 core/ffi로 내리고 셸에는 이벤트 변환만
- App Store 배포 시 mosh 백엔드(GPL C++ 임베딩)의 라이선스 문제가 iOS에서 더 첨예 → Rust SSP 재구현 동기 추가

---

## 8. 후속 프로젝트 제안

터미널 에뮬레이터 완성 시 확보되는 희소 자산: **VT 파서, 그리드 상태 머신, PTY/세션 계층, Metal 렌더러, FFI 파이프라인.**

### 1) 터미널 자산을 직접 확장

- **터미널 멀티플렉서 (Rust tmux)** — 자연스러운 다음 단계. `terminal-core`가 "서버 측 화면 상태" 역할 그대로, mosh의 상태 동기화 문제와 연결. detach/attach, 세션 영속성, 페인 관리.
- **세션 레코딩/리플레이 (asciinema 대체)** — 이미 replay fixture 인프라 보유로 절반 익숙. 녹화 포맷 + 웹 플레이어(파서를 WASM으로 컴파일 → `terminal-core`가 브라우저 재생 엔진). WASM 타겟 추가는 xcframework 경험의 연장선.

### 2) AI 도구 관심사와 교차

- **에이전트용 헤드리스 터미널 라이브러리** ⭐ — 가장 수요가 뜨거운 틈새. 코딩 에이전트는 TUI 앱 출력을 "이해"해야 하는데 raw 바이트는 LLM에 쓰레기. `terminal-core`를 `@xterm/headless`의 Rust 대항마로 패키징 + "현재 화면을 구조화 텍스트/스크린샷으로 직렬화 + diff 추출" API. 에이전트 샌드박스·TUI 자동 테스트·CI에서 사용. **기존 코드 재사용률 최고.**
- **AI 네이티브 터미널 기능** — OSC 633 스타일 shell integration으로 명령 단위 블록 추적, 에러 출력 인라인 AI 설명, 자연어→명령 변환. Warp가 검증한 시장이지만 자기 코어 + 오픈소스 포지션은 다름.

### 3) 다른 관심사와 합류

- **whisper.cpp 키보드 + iOS 터미널** — 음성 입력 결합. "모바일 터미널 타이핑이 고통"이라는 실제 문제의 답. 두 프로젝트의 FFI/메모리 제약 노하우 결합. 음성→셸 명령은 AI 보정과 연결.
- **Skia 기반 TUI/게임 렌더링** — 터미널 그리드 위 게임 엔진(kitty graphics를 프레임버퍼로) 또는 셀 그리드 렌더러의 게임용 일반화.

### 추천 우선순위

> **2번의 헤드리스 라이브러리** — 작업량 대비 재사용률 압도적(코어 완성), 에이전트 인프라 수요 정점, 멀티플렉서/AI 터미널로 가는 길의 필수 빌딩 블록. 1번 멀티플렉서가 그 위에 자연스럽게 쌓임.

---

## 9. Tauri 웹뷰 + 네이티브 터미널 조합

**결론: 가능하다.** 단 "공식 1급 기능 + 수동 통합"의 조합이고 일부는 unstable 영역.

### 패턴 1 — 멀티 웹뷰만 (터미널도 웹뷰에, xterm.js)

가장 안전하나 "네이티브 터미널"이 아니므로 본류는 아님. 참고: Rust 백엔드 `portable-pty` + IPC + xterm.js가 표준 패턴.

### 패턴 2 — Tauri 멀티 웹뷰 + 네이티브 뷰 수동 삽입 (질문의 핵심)

Tauri v2 구조가 이를 허용. 멀티 웹뷰가 unstable feature flag 뒤에 추가됨. `WindowBuilder`로 웹뷰 없는 순수 윈도우 생성 후 `Window::add_child(WebviewBuilder.., LogicalPosition, LogicalSize)`로 배치.

> **중요**: macOS에서 WKWebView는 그냥 NSView. Tauri 윈도우에서 `ns_window()`/raw-window-handle로 NSWindow를 얻으면, 웹뷰와 **형제(sibling) NSView로 CAMetalLayer 기반 터미널 뷰를 직접 `addSubview`** 가능. 앞서 설계한 M4(Rust Metal → CAMetalLayer) 구조가 그대로 들어맞음 — Swift 셸 대신 Tauri 윈도우가 호스트.

```mermaid
flowchart TD
    NW["NSWindow (Tauri Window, 웹뷰 없이 생성)"]
    NW --> WK["WKWebView<br/>← add_child<br/>(UI 패널: 탭바·설정·AI 패널)"]
    NW --> TV["TerminalNSView<br/>← 직접 addSubview<br/>(CAMetalLayer + terminal-core)"]
```

**직접 책임져야 하는 것**
- **레이아웃 동기화**: 윈도우 resize 시 웹뷰 위치/크기(`auto_resize`는 단순 케이스만) + 터미널 뷰 frame 직접 갱신. Tauri 이벤트 → 양쪽 reposition.
- **포커스/입력 라우팅**: 터미널 NSView가 first responder 되도록 클릭 처리, IME(`NSTextInputClient`)도 이 뷰에서. 웹뷰 ↔ 터미널 포커스 전환 로직.
- **z-order/투명도**: 웹뷰를 터미널 위에 오버레이(명령 팔레트 등)하려면 웹뷰 투명 배경 설정 — 가능하나 플랫폼별 다듬기 필요.

> **unstable의 의미**: API 디자인 미확정, 멀티 웹뷰 미표시 류 버그 리포트 존재. **버전 고정 + 직접 검증 전제.**

### 패턴 3 — 역방향: 네이티브 앱에 웹뷰 삽입 (Tauri 없이 wry만)

기존 `minimal-terminal-app`의 AppKit 구조 유지 + Tauri 하부 라이브러리 `wry`만 가져와 NSView 자식으로 웹뷰 삽입. IPC/번들링/플러그인은 포기하지만 침습 최소. **"터미널이 주인공, 웹뷰는 보조 패널"이면 이 패턴 추천.**

### 플랫폼 제약

- **Linux**: webkitgtk에선 멀티 웹뷰/자식 뷰 합성 제약 큼 → 이식성 떨어짐. **macOS(+Windows WebView2)까지가 현실적 범위.**
- **iOS**: Tauri v2가 iOS 지원하나 멀티 웹뷰+커스텀 네이티브 뷰 조합은 데스크톱만큼 정리 안 됨 → **iOS는 기존 계획(Swift 셸 + UIKit) 유지가 나음.**

### 정리

웹뷰 UI ↔ Rust(Tauri command/event) ↔ `terminal-core`는 **같은 프로세스라 FFI조차 불필요.**
선택 기준: **"Tauri 위에 터미널"(패턴 2) vs "터미널 앱에 wry"(패턴 3)는 어느 쪽이 주도권을 갖는 앱이냐로 결정.**

---

## 10. ChatGPT 교차 검토 (보완 관점)

[ChatGPT 공유 대화](https://chatgpt.com/share/6a2bbf2f-3878-83ee-a183-e211edca69c1)는 동일한 주제(iOS 터미널, Kitty 프로토콜, Kitty 리팩토링, xterm.js, mosh, 모노레포, 후속 프로젝트, Tauri)를 다뤘다. 결론은 대체로 1~9장과 수렴하나, 아래는 **추가로 가치 있는 내용**과 **두 관점이 갈리는 지점**이다.

### 10.1 iOS 터미널 — SwiftTerm 레퍼런스와 MVP 로드맵

- **`migueldeicaza/SwiftTerm`** — Swift용 VT100/xterm 엔진(UI 무관) + iOS(UIKit)/macOS(AppKit) 프론트엔드. iOS SSH 클라이언트 샘플 **SwiftTermApp**(SwiftUI)도 공개. → Rust 코어 대신 검토할 수 있는 **Swift 네이티브 레퍼런스**.
- 세션 백엔드에 **WebSocket PTY** 옵션 추가 제시: 원격 에이전트가 서버에서 `forkpty/openpty`로 PTY를 만들고 iOS 앱은 뷰어+입출력 클라이언트만 담당.
- FFI 코어 인터페이스 구체안:
  ```rust
  pub struct TerminalCore { /* grid, cursor, scrollback, parser */ }
  impl TerminalCore {
      pub fn feed(&mut self, bytes: &[u8]);
      pub fn resize(&mut self, cols: u16, rows: u16);
      pub fn input_key(&mut self, key: KeyEvent) -> Vec<u8>;
      pub fn snapshot(&self) -> TerminalSnapshot;  // Swift가 TextKit/CoreText/Metal로 렌더
  }
  ```
- **재사용 시 주의 대상**: `winit`, `glutin`, `wgpu` window integration, platform PTY, desktop keyboard/window 코드 — Alacritty/Rio/WezTerm은 데스크톱 windowing·GPU·PTY와 강결합 → **terminal core만 분리**가 원칙.
- **MVP 로드맵**:

| 단계 | 범위 |
|------|------|
| **MVP 1** | iOS 터미널 뷰 + SSH 접속 + 키 입력/복붙 + resize + ANSI color + scrollback |
| **MVP 2** | tmux 호환성 개선, 외부 키보드 단축키, 폰트/테마, 세션 저장, SFTP 파일 브라우저 |
| **MVP 3** | WebSocket remote PTY 에이전트, container/devbox 연결, snippets/command palette |

> 두 관점 공통 결론: **"iOS에서 로컬 셸"이 아니라 "고품질 터미널 뷰 + SSH/원격 PTY 클라이언트"** 가 제품성·앱스토어 통과·난이도 면에서 가장 안전.

### 10.2 Kitty 프로토콜 — Rust 레퍼런스 현황과 추천도

- Kitty 프로토콜은 5개 집합으로 봄: Graphics / Keyboard / Terminal Protocol Extensions / **Remote Control** / Shell Integration.
- **Rust 터미널 레퍼런스별 Kitty 지원**:

| 터미널 | 언어 | Kitty Keyboard | Kitty Graphics | 비고 |
|--------|------|:---:|:---:|------|
| **WezTerm** | Rust | ✅ | — | 자체 `termwiz` 엔진 — 최고 레퍼런스 중 하나 |
| **Rio** | Rust | ✅ | ✅ | WebGPU 기반, PNG/RGB(24bit) 등 지원 |
| **Alacritty** | Rust | 일부/논의 | — | 구현 이슈 다수 |
| Ghostty / iTerm2 / foot | — | ✅ | — | Keyboard 지원 현대 터미널들 |

- **용도별 추천도** (ChatGPT 평가):

| 용도 | 추천도 |
|------|--------|
| VT100/xterm 호환 에뮬레이터 | ★★★★★ |
| TUI 앱 실행 / 이미지 표시 | ★★★★★ |
| SSH 클라이언트 | ★★★★☆ |
| iOS 터미널 앱 | ★★★☆☆ |
| 범용 터미널 표준 채택 | ★★☆☆☆ |

- 구현 우선순위: ANSI/VT/xterm → **Kitty Keyboard(최우선, 효과 대비 구현량 적음)** → OSC52/Hyperlink/Bracketed Paste → Kitty Graphics → Sixel. → **1~9장의 Phase A→C 순서와 동일.**

### 10.3 Kitty 리팩토링 — Capability 모델과 명명 주의

1~9장의 Phase A~D를 ChatGPT는 K001~K008로 더 잘게 나눴고, 두 가지 고유 포인트가 있다.

- **Capability를 명시적 구조체로**:
  ```rust
  pub struct TerminalCapabilities {
      pub kitty_keyboard: bool,
      pub kitty_graphics: bool,
      pub osc52: bool,
      pub bracketed_paste: bool,
      pub sgr_mouse: bool,
  }
  ```
- **명명 주의** ⚠️ — 프로젝트를 **"Kitty-compatible terminal"이라 부르지 말 것.** graphics·keyboard·text sizing·drag&drop·file transfer·notifications·color control까지 기대하게 됨. 정확한 표현은:
  > **"xterm-compatible terminal emulator with Kitty extensions"**
- `TERM=kitty`로 바꾸지 말 것(1~9장 Phase D와 동일). 대신 `TERM_PROGRAM=minimal-terminal` + Kitty query 응답.
- 권장 PR 분할:
  ```text
  PR 1: Keyboard protocol abstraction (동작 변화 없음)
  PR 2: Kitty keyboard mode parser + response queue
  PR 3: Kitty CSI-u key encoding
  PR 4: Kitty graphics parser only (렌더링 없음)
  PR 5: PNG image display MVP
  ```
- 검증: `kitten icat`보다 **실제 TUI**(yazi·nvim·ranger 이미지 프리뷰)로 확인.

### 10.4 xterm.js — "지원 안 하는 것" 목록

5장을 보완. xterm.js가 **명시적으로 다루지 않는** 영역(= 직접 구현 또는 애드온 필요):

| 미지원 | 비고 |
|--------|------|
| PTY / Shell | `forkpty`/`openpty` 없음 — 별도 |
| SSH | 별도 구현 |
| Sixel / **Kitty Graphics** | 사실상 없음 (문자 기반 터미널 철학) |
| Kitty Keyboard | 부분적, 완전 구현 아님 |
| 터미널 멀티플렉서(tmux/screen) | 별도 |

> 결론(공통): `terminal-core`의 목표는 **"xterm.js 코어 수준 호환성 확보 + Kitty Keyboard + Kitty Graphics"** → 오히려 xterm.js보다 현대적인 터미널이 됨.

### 10.5 mosh — 세션 추상화와 난이도 표

6장을 보완. 핵심은 **mosh를 바이트 스트림과 섞지 않는 세션 추상화**:

```rust
pub trait TerminalSession {
    fn send_input(&mut self, input: InputEvent);
    fn resize(&mut self, cols: u16, rows: u16);
    fn poll_update(&mut self) -> SessionUpdate;
}
// SSH  → SessionUpdate::Bytes(Vec<u8>)
// mosh → SessionUpdate::ScreenDiff | SessionUpdate::RemoteState
```

- 구현 난이도 평가:

| 항목 | 난이도 |
|------|:---:|
| SSH bootstrap / UDP transport / mosh-server 파싱 | 중 |
| SSP 재구현 / AES-OCB 호환 / local echo·prediction | 높음 |
| terminal-core와 상태 동기화 | **매우 높음** |
| iOS background/roaming 대응 | 높음 |

- 로드맵: SSH 원격 터미널 완성 → 세션 trait 도입 → mosh-server bootstrap → UDP/heartbeat → **공식 C++ mosh client 코어 래핑 검증** → Rust native SSP는 장기 분리. → **1~9장의 "옵션 1 먼저, 옵션 2 장기" 결론과 일치.**

### 10.6 모노레포 — 더 세분화된 crate 분리

7장을 보완. ChatGPT는 crate를 더 잘게 나눈다:

```text
crates/
├── terminal-core/            # ANSI/VT/xterm/Kitty 상태 머신
├── terminal-renderer-core/   # grid → draw model 변환 (RenderSnapshot)
├── terminal-session/         # 공통 Session trait
├── terminal-ssh/             # iOS/macOS 공통 SSH
├── terminal-pty-macos/       # macOS local PTY
└── terminal-ffi/             # Swift용 C ABI / UniFFI
```

- **차이점**: 1~9장은 렌더러를 `terminal-renderer` 단일 crate로 두고 Metal 백엔드를 포함시키지만, ChatGPT는 **`terminal-renderer-core`(grid→draw model 변환, 플랫폼 무관)** 를 별도로 떼어 macOS/iOS가 각자 그리게 함. `RenderSnapshot`(rows/cursor/selection)을 중간 표현으로.
- 첫 PR 권장: **`terminal-session` trait 도입 + macOS 기존 동작 유지** (1~9장 M1과 동일 철학).
- 핵심 판단(공통): "하나의 Rust 앱을 iOS에 포팅"이 아니라 **"Rust 터미널 엔진 + Apple 네이티브 앱 셸"** 재구성.

### 10.7 후속 프로젝트 — 가장 큰 견해 차이 ⭐

8장과 **우선순위가 갈린다.** 같은 자산을 두고 두 AI가 다른 1순위를 제시했다.

| 출처 | 1순위 추천 | 근거 |
|------|-----------|------|
| **Claude (8장)** | **에이전트용 헤드리스 터미널 라이브러리** | 코드 재사용률 최고, 에이전트 인프라 수요 정점, 다른 방향의 빌딩 블록 |
| **ChatGPT (본 절)** | **ACP 기반 AI Terminal** (Claude Code/Codex/OpenAI Agent 연결) | 사용자의 ACP/MCP·코딩 에이전트 관심사 반영, 기존 Kitty/SSH/Mosh 학습 전부 재사용 |

- ChatGPT의 전체 추천 순위: ① ACP AI Terminal → ② tmux 대체(`minimal-mux`, AI 세션 요약 포함) → ③ Observability TUI(kubectl/otel/prometheus + ratatui) → ④ Terminal Knowledge Base(Markdown+SQLite+RAG, "Second Brain") → ⑤ Yazi급 파일 관리자(Kitty Graphics 활용) → ⑥ Agent Workspace(Terminal+File Tree+Agent Chat+Diff+Task Graph) → ⑦ iPad/iPhone Terminal.
- ChatGPT 제안 로드맵: `Minimal Terminal → Kitty Keyboard/Graphics → SSH/Mosh → ACP Client → AI Terminal → Agent Workspace`.

```mermaid
flowchart LR
    subgraph 공통 자산
        A["완성된 터미널 코어<br/>VT파서·그리드·세션·렌더러·FFI"]
    end
    A --> C1["Claude 1순위<br/>헤드리스 에이전트 라이브러리"]
    A --> G1["ChatGPT 1순위<br/>ACP 기반 AI Terminal"]
    C1 -.수렴.-> X["Agent Workspace<br/>(양쪽 모두 장기 종착지로 지목)"]
    G1 -.수렴.-> X
```

> **종합 해석**: 두 추천은 충돌이 아니라 **레이어가 다름**. 헤드리스 라이브러리(Claude)는 *기반*, ACP AI Terminal(ChatGPT)은 그 위의 *제품*. 둘 다 **Agent Workspace**를 장기 종착지로 본다. → 헤드리스 코어를 먼저 다지고 그 위에 ACP/AI Terminal을 얹는 순서가 두 관점을 모두 만족.

### 10.8 Tauri — 난이도별 3가지 방식

9장(패턴 1~3)과 동일한 결론을, ChatGPT는 **난이도 축**으로 재정리:

| 방식 | 구조 | 9장 대응 |
|------|------|----------|
| **쉬움** | Tauri WebView + xterm.js + Rust PTY 백엔드 | 패턴 1 |
| **중간** | 한 윈도우에 멀티 WebView (앱 UI + 터미널 frontend, v2 `unstable`) | 패턴 2의 웹뷰 부분 |
| **고난도** | WebView + **네이티브 터미널 뷰 임베드**(NSView/Metal, HWND/DirectWrite, GTK) | 패턴 2/3 핵심 |

- 권장 최종 구조(공통): **Tauri를 앱 셸로, 터미널은 네이티브 child view**. WebView엔 sidebar·tabs·settings·**agent chat**·command palette.
- 단계: `Tauri+xterm.js(MVP) → Tauri plugin으로 macOS 네이티브 뷰 삽입 → Windows/Linux 확장 → WebView UI + 네이티브 렌더러 완전 통합`.
- 직접 처리 필요(공통): resize/layout sync, focus sync, keyboard routing, IME/clipboard/drag.

---

## 11. VT 적합성 테스트 전략과 라이선스 (vttest · esctest)

> 인프라 리뷰에서 "VT 적합성을 어떻게 검증할 것인가"와 "검증 도구의 라이선스가 **clean-room 정책**(copyleft 소스를 읽지 않아 코드 출처(provenance)를 깨끗이 유지)에 안전한가"를 함께 검토한 결과의 판단이다. 4장의 replay fixture·compatibility matrix, 5장의 DSR/DA/DECRQM 응답 구현과 직접 맞물린다.

### 11.1 배경 — "VT 테스트"는 두 가지다

| 도구 | 제작 | 방식 | 자동화 |
|------|------|------|--------|
| **vttest** | Thomas Dickey | **메뉴 기반 대화형** — 사람이 화면 보고 키 눌러 검증 | ❌ 시각 확인 필요 → CI 어려움 |
| **esctest** | iTerm2 (George Nachman) → freedesktop | **자가 검증** — 시퀀스를 보내고 DSR/CPR/DECRQM/DA **응답으로 상태를 단언** | ✅ 사람 불필요 → CI 적합 |

- 두 도구는 **검증 대상이 다르다**: vttest는 *눈으로 보는 렌더 결과*(박스/문자셋/커서 모양/double-width 등), esctest는 *터미널의 응답*(커서 위치·모드 상태).
- 코어는 이미 esctest가 의존하는 자가검증 채널을 갖추고 있다: **DSR 5n/6n(CPR), DA1/DA2, DECRQM**. → 응답 검증의 토대가 마련돼 있음.
- 기존 인프라와의 접점: **3-way 오라클**(libvterm · Alacritty · Ghostty 스냅샷 골든 비교)은 *렌더된 화면 상태*를 비교한다. esctest형 응답 검증과 **상호 보완적**이다 — 스냅샷 오라클이 못 잡는 DSR/DECRQM/커서-질의 버그를 응답 검증이 잡는다.

### 11.2 라이선스 확인 (clean-room 관점)

| 도구 | 라이선스 | 판단 |
|------|----------|------|
| **vttest** | **BSD (permissive)** ✅ | 2007년 Thomas Dickey가 옛 "noncommercial" → BSD로 재라이선스. **GPL 아님** — 우려 없음 |
| **esctest** | **GPL-2.0** ⚠️ | iTerm2 유래(GPL-2.0), freedesktop 이전. copyleft |

> ⚠️ 흔한 오해 정정: **vttest는 GPL이 아니라 BSD다.** "VT 테스트 = GPL"이라는 선입견은 esctest에만 해당한다.

### 11.3 판단 1 — GPL(esctest)이 코어를 오염시키나?

**법적으로는 아니다(단 조건부).** GPL 도구를 **외부 black-box 테스트 러너**로 돌리는 것(별도 프로세스가 PTY로 코어를 구동하고 pass/fail만 봄)은 코어에 GPL을 강제하지 않는다. GPL은 **배포·링크·파생**에 미치고, 프로그램의 *출력*이나 *별도 프로세스*("mere aggregation")에는 미치지 않는다 — `gcc`·`bash`·`gdb` 같은 GPL 도구로 비-GPL 소프트웨어를 빌드/테스트하는 것과 동일.

그러나 **이 프로젝트의 clean-room 정책은 법보다 엄격**하다(copyleft 소스를 *읽지 않아* provenance를 깨끗이 유지). 그래서 esctest를 쓴다면:

| | 행위 |
|---|------|
| ✅ **허용** | 레포 **밖** dev 의존성으로 설치(pip/clone, gitignore) → 스크립트로 호출 → **pass/fail만** 보는 순수 black-box. 파서에 로직을 베끼지 않음 |
| ❌ **회피** | esctest 소스를 **레포에 vendoring**, 테스트 케이스를 **읽어 코어 동작에 반영** (= clean-room 위반) |

### 11.4 판단 2 — vttest를 로컬 검증용으로

**적극 추천.** BSD라 라이선스 우려가 전혀 없고, VT 적합성 **수동 시각 검증의 사실상 표준**이다.

- `brew install vttest`(또는 소스 빌드) → dev 빌드 안에서 실행 → 메뉴를 돌며 눈으로 확인: 커서 이동, 박스/라인 드로잉, 문자셋(DEC special graphics), double-width/height 줄, 커서 모양, 스크롤 영역 등.
- BSD라 원하면 **vttest 화면이 내보내는 이스케이프 스트림을 캡처해 3-way 오라클 픽스처로** 추가하는 것도 가능(실전 검증된 케이스로 커버리지 확장, 검증 로직 재사용).

### 11.5 판단 3 — esctest "효과"를 자체 테스트로 (white-box 우위)

**핵심 결론: esctest를 직접 쓰지 않아도 동등 이상의 적합성 검증이 된다.** 우리가 **white-box**(테스트와 터미널이 같은 프로세스)이기 때문이다.

esctest의 가치는 두 가지인데, 둘 다 우리가 더 잘하거나 동등하게 할 수 있다:

| esctest의 강점 | 우리 방식 (white-box) |
|----------------|----------------------|
| 자가 검증(응답으로 화면 상태를 *추론*) | `core.cells[i]`를 **직접 단언** — 더 정확, 셀 속성·스크롤백·reflow까지 검사(esctest는 불가) |
| 응답 검증(DSR/CPR/DECRQM/DA) | `core.pendingResponse()`를 **기대 바이트와 직접 비교**(이미 DECRQM 추가 시 적용) |
| 단일 터미널 자가검증 | **3-way 오라클**(libvterm·Alacritty·Ghostty 실제 터미널 대조)로 **더 엄격** |

→ esctest = "외부에서 응답으로 추론하는 black-box 적합성", 우리 = "내부에서 직접 단언 + 3개 실제 터미널 대조" = **상위 호환**.

**정직한 비용 한 가지**: esctest가 공짜로 주는 건 **케이스 카탈로그**(누가 어떤 엣지 케이스를 골라뒀는지)다. 이건 우리가 **공개 명세에서 직접 재도출**해야 한다 — 손이 더 가지만 provenance가 우리 소유로 깨끗해진다.

> 케이스 출처 규칙: esctest 케이스를 **읽어 베끼면 안 됨**(GPL 읽기 = clean-room 위반). 대신 **ECMA-48 / DEC STD 070 / xterm ctlseqs** + 이미 읽고 있는 **MIT/Apache 레퍼런스(libvterm·Alacritty)** 동작에서 케이스를 만든다(= 오라클에서 이미 쓰는 허용 방식).

**esctest 카테고리 → 자체 구현 매핑**:

| esctest 영역 | 우리 방식 |
|--------------|-----------|
| 커서 이동(CUU/CUD/CUF/CUB/CUP/HVP) | `core.cursor` 직접 단언 + CPR 응답 검증 |
| 스크롤 영역/원점(DECSTBM/DECOM) | 셀 grid 단언 + 3-way 오라클 |
| Erase(ED/EL)·Insert/Delete(IL/DL/ICH/DCH) | grid 단언 + 오라클 |
| 탭(HTS/TBC/CHT/CBT) | 커서 col 단언 |
| 모드 질의(DECRQM)·DA·DSR | `pendingResponse` 바이트 비교(확장) |
| 문자셋(SCS/DEC special graphics) | grid codepoint 단언 + 오라클 |

### 11.6 결론 및 권장 경로

```mermaid
flowchart TD
    Q["VT 적합성 검증 도구"] --> V{라이선스 / 용도}
    V -->|"vttest · BSD ✅"| VW["로컬 수동 시각 점검<br/>(즉시 도입 · 청정)"]
    V -->|"esctest · GPL-2.0 ⚠️"| EW["직접 사용 회피<br/>(clean-room: 소스 읽기·vendoring 금지)"]
    VW --> VWO["(선택) 화면 시퀀스를<br/>3-way 오라클 픽스처로 캡처"]
    EW --> SELF["자체 spec 기반<br/>응답-적합성 스위트로 동등 효과 확보"]
    SELF --> SRC["출처: ECMA-48 · DEC STD 070 ·<br/>xterm ctlseqs · MIT/Apache 레퍼런스"]
    VWO --> DONE["GPL 없이<br/>'esctest 효과 + 그 이상'"]
    SELF --> DONE
```

1. **vttest(BSD) — 로컬 수동 + 오라클 픽스처**: `mise run vttest`류로 dev 앱에 띄워 시각 점검하는 워크플로 문서화. 필요 시 화면 시퀀스를 오라클 골든으로 캡처.
2. **esctest 대신 자체 spec 기반 응답-적합성 스위트**: GPL 회피를 위해 vendoring/reading 없이, 공개 명세에서 DSR·CPR·DECRQM·DA 응답 적합성 테스트를 직접 작성. 기존 오라클 + DSR/DECRQM unit 위에 "응답 적합성" 스위트로 확장.

> **요지**: vttest는 *로컬 검증에 바로 도입(권장)*, esctest는 *GPL이라 직접 쓰지 않고 동등 효과를 자체 spec 테스트로 확보*. 이 조합이 clean-room 정책에 가장 안전하면서 "esctest 효과 + 그 이상"을 준다.

---

## 12. 주요 터미널 에뮬레이터 비교 (iTerm2 · kitty · WezTerm · Ghostty)

이 프로젝트는 Rust 코어(`terminal-core`)를 FFI로 macOS/iOS에 얹는 구조다. 그래서 현존하는 대표 에뮬레이터들이 **어떤 언어로, 어떤 렌더링 백엔드로, 어떤 아키텍처 분리로** 같은 문제를 풀었는지가 직접적인 레퍼런스가 된다. 네 개를 고른 이유:

- **iTerm2** — macOS 네이티브(AppKit + Metal) 경로의 사실상 표준. 이 문서의 "macOS 앱 계층"이 참조할 본보기.
- **kitty** — 이 문서 3~4장에서 구현 대상으로 삼는 **Kitty 프로토콜(graphics·keyboard)** 의 출처.
- **WezTerm** — **Rust**로 작성되고 `term`/`mux`/`config` crate로 분리한, 본 프로젝트와 가장 닮은 아키텍처.
- **Ghostty** — 8장에서 제안한 "임베더블 헤드리스 라이브러리(`libghostty`)" 패턴을 실제로 추구하는 최신 사례.

### 12.0 한눈에 보는 연혁

```mermaid
timeline
    title 대표 터미널 에뮬레이터 등장 흐름
    2002 : 원조 iTerm 출시 (SourceForge)
    2010 : George Nachman이 iTerm을 fork → iTerm2 (Google 20% time)
    2017 : kitty 첫 공개 (Kovid Goyal) — GPU·프로토콜 확장
    2018 : iTerm2 Metal 렌더러(v3.2) / WezTerm 개발 시작
    2021 : Ghostty 개인 사이드 프로젝트 착수 (Mitchell Hashimoto)
    2022 : WezTerm 첫 공개 릴리스 (9월)
    2024 : Ghostty 1.0 공개 (12/26, MIT)
```

### 12.1 iTerm2 — macOS 네이티브 기능 끝판왕

| 항목 | 내용 |
|------|------|
| 제작/유지 | George Nachman (15년+ 단독 유지보수) |
| 출시 | **원조 iTerm 2002** → 정체 → **2010년 Nachman이 fork → iTerm2** |
| 언어 | **Objective-C** 주력, **2018년경부터 Swift** 도입 |
| UI/렌더링 | Cocoa/AppKit 네이티브 + **Metal GPU 렌더러(v3.2, 2018년경)** |
| 플랫폼 | **macOS 전용** |
| 라이선스 | GPL-2.0-or-later |

- 원조 **iTerm**(2002, SourceForge)은 2006년 이후 사실상 멈췄고, Nachman이 2010년 구글 코드에서 fork해 **iTerm2**로 되살렸다(처음엔 버그 픽스 위주, Google 20% time). 2011년 GitHub로 이전.
- **"기능이 가장 많은 터미널"** 이라는 평판의 근원: tmux 통합(`-CC` 제어 모드), Python 스크립팅 API, split pane, triggers, shell integration, 검색, 배경 이미지 등.
- Metal 렌더러 도입 과정에서 **서브픽셀 안티앨리어싱**이 오랫동안 GPU 전환의 발목을 잡았다는 회고가 있다 — GPU 터미널 렌더링의 대표적 난제.

> 이 프로젝트 관점: macOS 앱 계층이 따라야 할 **AppKit + Metal 네이티브** 경로의 살아있는 레퍼런스. 단, iTerm2는 코어/UI가 한 덩어리(monolithic)라, 이 문서가 지향하는 코어/FFI 분리와는 대조된다.

### 12.2 kitty — GPU·프로토콜 확장의 진원지

| 항목 | 내용 |
|------|------|
| 제작 | Kovid Goyal (Calibre 전자책 관리자 저자) |
| 출시 | **2017** |
| 언어 | **C**(성능 핵심) + **Python**(UI·설정·`kittens` 플러그인) |
| 렌더링 | **OpenGL**(3.3+). 무거운 UI 툴킷 의존 없음 → 이식성 ↑ |
| 플랫폼 | Linux · macOS |
| 라이선스 | GPL-3.0 |

- "기존 에뮬레이터가 성능·확장성·정확성 요구를 못 채워서" 직접 만들었다는 동기.
- 렌더링은 **글리프 텍스처 아틀라스** 방식 — 글리프를 한 번만 래스터화해 텍스처로 캐싱하고 이후엔 참조만 한다. 비용이 화면 글자 수가 아니라 **고유 글리프 수**에 비례.
- 시그니처 기여 둘:
  - **Kitty Graphics Protocol** — APC 시퀀스 기반(대부분 에뮬레이터가 APC를 무시 → 안전). 단말은 RGB/RGBA/PNG 픽셀만 이해하면 됨(포맷 비의존). → 이 문서 [3장](#3-kitty-프로토콜)·[Phase C](#phase-c--graphics-protocol-가장-큰-작업)의 대상.

    > **APC란?** **A**pplication **P**rogram **C**ommand. ANSI/ECMA-48이 정의한 문자열형 제어 시퀀스의 하나로, `ESC _`(`0x1B 0x5F`)로 시작해 `ST`(String Terminator, `ESC \`)로 끝난다. CSI/OSC/DCS처럼 표준이 의미를 못 박아 둔 게 아니라 **"애플리케이션이 임의로 정의해 쓰라"** 고 비워 둔 통로다(→ 도입부 분류는 [0.3](#03-ansi-이스케이프-시퀀스-구조) 참고).
    > kitty가 이미지를 이 APC에 실어 보내는 이유가 바로 여기에 있다 — **APC를 모르는 터미널은 그 구간을 통째로 무시**하므로, graphics를 지원하지 않는 단말에서도 화면이 깨지지 않고 그냥 아무 일도 일어나지 않는다(graceful degradation). 반대로 그래서 **APC 파싱을 갖추지 않은 파서(xterm.js·vte 등)에서는 kitty graphics가 동작하지 않는다**(→ [5장](#5-xtermjs-코어-기능-범위)).
  - **Kitty Keyboard Protocol** — 복잡한 키 조합 구분·저지연 입력. → [Phase A](#phase-a--kitty-keyboard-protocol-최우선)의 최우선 구현 대상.

> 이 프로젝트 관점: **구현해야 할 프로토콜 명세의 1차 출처**. kitty 자체는 GPL-3.0이라 코드 차용은 피하되([11장](#11-vt-적합성-테스트-전략과-라이선스-vttest--esctest)의 clean-room 논리와 동일), **공개 프로토콜 명세**를 보고 독립 구현하면 된다.

### 12.3 WezTerm — Rust로 짠, 가장 닮은 아키텍처

| 항목 | 내용 |
|------|------|
| 제작 | Wez Furlong |
| 출시 | 개발 시작 **~2018**, 첫 공개 릴리스 **2022-09** |
| 언어 | **Rust** (단일 바이너리) |
| 렌더링 | GPU 가속 — **wgpu + OpenGL** 백엔드 |
| 플랫폼 | Linux · macOS · Windows 10 · FreeBSD · NetBSD |
| 설정 | **Lua** 스크립트 (정적 설정이 아닌 풀 스크립팅) |
| 특징 | **내장 멀티플렉서** (tmux 대체), 세션 persist/reattach, 원격 멀티플렉싱 |

- 아키텍처를 **`term`(에뮬레이션) / `mux`(멀티플렉싱) / `config`(설정)** 서브시스템으로 모듈 분리 — 이 문서가 [7장](#7-macos--ios-동시-빌드-모노레포-재구성)에서 제안한 `terminal-core` / 세션 백엔드 / 설정 분리와 거의 같은 결.
- Rust 선택 이유로 메모리 안전성·GC 없는 동시성(탭·pane·SSH 다중 처리)을 든다.
- `wezterm-term`, `termwiz` 등 crate가 공개돼 있어 **Rust 에코시스템에서 직접 참조·차용 후보**(라이선스는 별도 확인 필요).

> 이 프로젝트 관점: **가장 직접적인 청사진**. 코어/멀티플렉서/설정 crate 분리, 단일 코어를 여러 프런트엔드에 얹는 발상이 본 문서의 모노레포 설계와 그대로 겹친다.

### 12.4 Ghostty — 네이티브 UI + 임베더블 라이브러리 지향

| 항목 | 내용 |
|------|------|
| 제작 | Mitchell Hashimoto (HashiCorp 공동창업자) |
| 출시 | **2021** 사이드 프로젝트 착수 → 비공개 베타(~2,000명) → **2024-12-26 1.0** |
| 언어 | **Zig** |
| 렌더링 | **macOS=Metal 네이티브 · Linux=OpenGL** (60fps 목표) |
| UI | 플랫폼 네이티브 — macOS Cocoa, Linux GTK4(+libadwaita). "진짜 네이티브 앱" |
| 플랫폼 | macOS · Linux (Windows는 로드맵) |
| 라이선스 | MIT |

- 차별점은 **"GPU 가속 + 플랫폼 네이티브 UI"** 의 동시 달성. 다수 에뮬레이터가 네이티브 툴킷을 "창 띄우기" 용도로만 쓰는 데 반해, Ghostty는 UI 자체가 네이티브다.
- macOS에서 **Metal을 네이티브로 사용**(kitty·Alacritty의 OpenGL→호환 레이어 경유와 대비) → ProMotion 120Hz·adaptive sync·전력 효율 이점 주장.
- **`libghostty`**: 에뮬레이터 코어를 임베더블 라이브러리로 떼어내려는 계획 — 이 문서 [8장](#8-후속-프로젝트-제안)의 "헤드리스 에이전트 라이브러리" 후속 제안과 정확히 같은 방향.
- 거버넌스: 2025-12 Hack Club 501(c)(3) 산하 비영리 전환(VC·광고·텔레메트리 없음). (보안 이력: CVE-2024-56803, 2024-12-31 → 1.0.1 즉시 수정.)

> 이 프로젝트 관점: **"네이티브 UI + 코어 분리(libghostty)"** 라는 두 마리 토끼가 본 문서의 목표(코어는 Rust, 셸은 플랫폼 네이티브)와 동일. 단 Ghostty는 Zig를 택했고, 이 프로젝트는 Rust + UniFFI 경계로 같은 그림을 그린다.

### 12.5 비교 요약

| | iTerm2 | kitty | WezTerm | Ghostty |
|---|--------|-------|---------|---------|
| 언어 | Obj-C/Swift | C + Python | **Rust** | Zig |
| 렌더링 | Metal | OpenGL | wgpu/OpenGL | Metal(mac)/OpenGL |
| 네이티브 UI | ◎ (AppKit) | △ (자체 OpenGL) | △ (자체 OpenGL) | ◎ (Cocoa/GTK4) |
| 플랫폼 | macOS only | Linux/mac | 5개 OS | mac/Linux |
| 설정 | GUI/plist | conf 파일 | **Lua** | conf 파일 |
| 멀티플렉서 | tmux 통합 | layout | **내장** | (탭/split) |
| 첫 출시 | 2010(iTerm 2002) | 2017 | 2022 | 2024 |
| 라이선스 | GPL-2.0+ | GPL-3.0 | MIT-ish | MIT |
| 코어 분리 | ✗ (monolith) | 부분 | ◎ (crate) | ◎ (libghostty 계획) |

### 12.6 이 프로젝트에 주는 시사점

```mermaid
flowchart LR
    K["kitty"] -->|"구현할 프로토콜 명세<br/>(graphics·keyboard)"| Core["terminal-core (Rust)"]
    W["WezTerm"] -->|"crate 분리 아키텍처<br/>term/mux/config"| Core
    G["Ghostty"] -->|"네이티브 UI + 코어 임베드<br/>(libghostty 패턴)"| FFI["terminal-ffi → 네이티브 앱"]
    I["iTerm2"] -->|"AppKit + Metal<br/>macOS 기능 기준선"| FFI
```

- **WezTerm**이 청사진에 가장 가깝다 → crate 분리 구조와 Rust 레퍼런스(`termwiz` 등)를 우선 참고.
- **kitty**는 코드가 아닌 **프로토콜 명세**의 출처 → clean-room으로 독립 구현.
- **Ghostty**의 `libghostty`는 "코어를 라이브러리로 떼어 네이티브 셸에 임베드"라는 방향이 일치 → 8장 후속 제안의 실증 사례.
- **iTerm2**는 macOS에서 기대되는 **기능 기준선**(tmux 통합·스크립팅·split)을 제시 → 무엇을 따라잡을지의 체크리스트.

> **출처**: [iTerm2(Wikipedia)](https://en.wikipedia.org/wiki/ITerm2) · [iTerm2 공식](https://iterm2.com/) · [iTerm2 Metal Renderer wiki](https://gitlab.com/gnachman/iterm2/-/wikis/Metal-Renderer/history) · [kitty 공식](https://sw.kovidgoyal.net/kitty/) · [kitty Graphics Protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/) · [kitty GitHub](https://github.com/kovidgoyal/kitty) · [WezTerm 공식](https://wezterm.org/) · [WezTerm GitHub](https://github.com/wezterm/wezterm) · [Ghostty 공식](https://mitchellh.com/ghostty) · ["Ghostty 1.0 is Coming"](https://mitchellh.com/writing/ghostty-is-coming)

---

## 부록: 전체 의사결정 맵

```mermaid
flowchart TD
    Core["terminal-core (순수 Rust)<br/>VT 파서 · 그리드 · 스크롤백"]

    Core --> KB["Kitty Keyboard<br/>(Phase A, 최우선)"]
    Core --> UL["Styled Underlines<br/>(Phase B)"]
    Core --> GFX["Kitty Graphics<br/>(Phase C, APC 파서 이슈)"]

    Core --> Session["세션 백엔드"]
    Session --> Local["LocalPty (macOS only)"]
    Session --> SSH["SSH (russh, 양 플랫폼)"]
    Session --> Mosh["Mosh (SSP)<br/>⚠ graphics와 동시 불가"]

    Core --> FFI["terminal-ffi<br/>UniFFI + C FFI"]
    FFI --> macOS["macOS 앱 (AppKit/Rust)"]
    FFI --> iOS["iOS 앱 (Swift/UIKit)"]
    FFI --> Tauri["Tauri/wry 하이브리드"]

    Core -.후속.-> Next["헤드리스 에이전트 라이브러리 ⭐<br/>멀티플렉서 · asciinema · WASM"]
```
