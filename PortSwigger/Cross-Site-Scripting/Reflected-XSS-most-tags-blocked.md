# Reflected XSS with Most Tags and Attributes Blocked (onresize + iframe)

> PortSwigger Web Security Academy — Reflected XSS into HTML context with most tags and attributes blocked

## 1. 문제 상황

이 랩은 검색 기능의 Reflected XSS 취약점이다. Reflected는 요청에 담긴 입력이 그 요청의 응답에 그대로 반사되는 취약점이다. Stored와의 차이는 저장 없이 반사만 되므로, 공격이 성립하려면 피해자가 악성 URL로 요청을 보내게 유도해야 한다는 점이다. (Stored는 그냥 그 페이지에 접속만 해도 터지므로 일반적으로 위험도가 더 높다.)

이 랩에는 두 가지 추가 조건이 있다. ① WAF가 대부분의 태그와 속성을 블랙리스트로 차단한다. ② 즉시 실행되는 수단(`<script>`, `onerror` 등)이 다 막혀서, 통과한 이벤트 핸들러도 자동으로 발동시킬 방법을 따로 만들어야 터진다.

목표는 피해자 브라우저에서 `print()`를 실행시키는 것.

## 2. 관찰

① `<script>alert(1)</script>`를 검색창에 넣었다. → "Tag is not allowed" 메시지. → WAF가 있고, 태그 이름을 보고 차단한다. `<script>` 외에 자주 쓰는 태그(`<img>`, `<svg>` 등)도 같은 방식으로 차단되는 것을 확인했다.

② 아무 의미 없는 커스텀 태그 `<xyz>`를 넣어봤다. → 통과. → 지금까지 테스트한 실제 태그들은 차단됐지만, 커스텀 태그는 막지 않는다. 즉 블랙리스트(리스트에 있는 것들만 막는 방식)를 사용한다고 짐작할 수 있었다.

③ 가설을 확인하려고 속성을 붙여봤다: `<xyz id=a onfocus=print() tabindex=1>` → "Attribute is not allowed". → 속성 추가하자 통과하던 `<xyz>`가 다시 막혔다. 속성도 태그와 동일한 블랙리스트 방식으로 거르는 것으로 보인다.

④ `onclick`, `onfocus` 등 유명한 이벤트를 몇 개 손으로 시도 → 다 막힘. → 손으로는 한계. 블랙리스트 가설이 맞다면 "목록에 안 든 희귀 이벤트"가 있을 것. 전수조사가 필요하다.

⑤ Burp가 없어서 브라우저 콘솔의 fetch로 전수조사했다. (fetch는 JS로 HTTP 요청을 보내는 API. Burp의 Intruder(요청 자동 반복 + 페이로드 치환 도구)가 하는 일을 스크립트로 흉내낸 것.)

```javascript
const events = ["onabort", "onbeforeinput", /* ... 100여 개 ... */ ];
(async () => {
  for (const ev of events) {
    const payload = `<xyz id=a ${ev}=1 tabindex=1>`;
    const res = await fetch('/?search=' + encodeURIComponent(payload));
    const text = await res.text();
    if (!/is not allowed/i.test(text)) {
      console.log('✅ 통과:', ev);
    }
  }
})();
```

→ 통과한 13개 이벤트를 찾았다: `onabort`, `onbeforeinput`, `oncancel`, `onemptied`, `onformdata`, `onpointercancel`, `onratechange`, `onresize`, `onscrollend`, `onslotchange`, `onstalled`, `onsuspend`, `ontouchcancel` → 나중에 Burp 설치 후 Intruder로 같은 걸 돌려 결과를 재확인했다.

⑥ 통과한 `onabort`를 넣어봤다: `<xyz id=a onabort=print() tabindex=1>` → 반사는 되는데 `print()`가 실행되지 않았다. → `onabort`는 리소스 로딩이 중단될 때 발생하는 이벤트인데, 평범한 페이지 방문으로는 이 사건이 안 일어난다. 즉 통과 ≠ 실행. 통과한 13개 중 "자동으로 발생시킬 수 있는" 이벤트가 필요하다.

⑦ 쓸만한 이벤트를 고르려 보니 `onresize`가 눈에 띄었다. 크기 변경은 바깥에서 내가 조종할 수 있는 유일한 사건이기 때문. 다만 `onresize`는 보통 `<body>`에 붙는데, `<body>`는 실제 태그이므로 WAF 통과 여부를 확인해야 했다 → 이벤트 때와 동일한 방식으로 태그 전수조사를 돌려 `<body>` 통과를 확인했다.

## 3. 원인

WAF가 블랙리스트 방식(허용 안 할 것 목록)으로 태그와 속성을 거른다. 그래서 커스텀 태그(`<xyz>`)와 희귀 이벤트(13개)는 목록에 없어서 통과한다.

하지만 이것만으로는 공격이 성립하지 않는다. 이벤트 핸들러는 그 사건이 실제로 발생해야 호출되기 때문이다. 통과한 13개 중 대부분은 자동으로 발생시킬 방법이 없다 (`onabort`, `onstalled` 등은 특정 로딩/리소스 상태에서만 터짐).

유일하게 외부에서 강제할 수 있는 것이 `onresize`였다. 크기는 바깥에서 조종 가능하기 때문. 그래서 `<body onresize=print()>` 구조로 가고, 이제 과제는 자동으로 리사이즈를 어떻게 일으킬 것인가로 좁혀진다.

## 4. 풀이

통과한 이벤트 중 자동 트리거가 가능한 건 `onresize`뿐이었다 (크기는 바깥에서 조종할 수 있으니까).

`<iframe>`은 페이지 안에 다른 페이지를 끼워넣을 수 있는 태그를 의미한다. 이걸 통해 `onresize`를 트리거할 수 있다. 왜 iframe이 트리거 역할을 하냐면, iframe 크기를 바꾸면 안쪽 페이지의 `<body>`도 같이 바뀌기 때문이다.

여기서 `onload` 이벤트 핸들러를 사용한다. `onload`는 요소의 로딩이 끝나면 발동되는 이벤트 핸들러 속성이다. `onload` 안에 `this.style.width='100px'`(iframe 자신의 폭을 100px로 변경)을 넣으면, iframe이 로드된 직후 자동으로 폭이 바뀌어 리사이즈가 일어난다.

Reflected XSS는 피해자가 악성 URL로 요청을 보내야 한다. 그래서 exploit server(PortSwigger가 공격자에게 빌려주는 함정 페이지 호스팅 서버)를 사용했다. 여기에 iframe이 담긴 HTML을 올리고 "Deliver to victim"을 누르면, 가상 피해자가 그 페이지를 방문하고 → 그 안의 iframe이 피해자 대신 랩에 악성 search 요청을 보낸다.

**전체 공격 흐름:**

```
피해자가 exploit server 페이지에 방문
→ 페이지 안의 iframe이 랩 검색 URL(?search=<body onresize=print()>)을 로드
→ 랩 서버가 페이로드를 응답에 반사 → iframe 안에 <body onresize=print()> 꽂힘
→ iframe 로드 완료 → onload 발동 → iframe 폭이 100px로 변경
→ 안쪽 <body> 리사이즈 → onresize 발동 → print() 실행
```

**최종 페이로드** (exploit server의 Body 칸):

```html
<iframe src="https://0afd00c504d6e5db807d034100c80085.web-security-academy.net/?search=%3Cbody%20onresize%3Dprint()%3E" onload="this.style.width='100px'"></iframe>
```

## 5. 방어

이 취약점은 세 가지 수준에서 막을 수 있다. 각 층은 서로를 보완한다.

### (1) WAF 수준 — 블랙리스트 → 화이트리스트

이번 랩에서 WAF는 블랙리스트(차단할 태그/속성 목록)로 입력을 걸렀다. 문제는 블랙리스트는 빠진 이름 하나만 있어도 뚫린다는 점이다. 실제로 이번 랩은 희귀 이벤트 13개(`onresize` 등)와 `<body>` 태그가 목록에서 누락돼 있어서 뚫렸다.

→ 근본 대책은 화이트리스트(허용할 것만 명시)로 바꾸는 것. 예: "검색 입력은 알파벳·숫자·공백만 허용". 다만 화이트리스트는 기능 요구사항이 바뀔 때마다 유지·관리가 까다롭다는 단점이 있다. 그래서 WAF는 어디까지나 방어의 보조 수단이지, 혼자서는 불완전하다.

### (2) 애플리케이션 수준 — 올바른 HTML Escape (가장 중요)

진짜 근본 방어는 애플리케이션이 사용자 입력을 HTML로 반사할 때 올바르게 escape하는 것이다. 사용자 입력을 HTML 응답에 포함시킬 때, 특수문자를 HTML 엔티티로 치환하면 브라우저가 그걸 코드가 아니라 글자로 해석한다.

| 원본 | 엔티티 |
|------|--------|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `'` | `&#39;` |
| `&` | `&amp;` |

주의: 모든 특수문자를 "전부" 치환해야 한다 (저번 Stored DOM XSS 랩에서 `/g` 플래그 빠뜨려서 뚫린 거랑 같은 실수를 서버 측에서 해도 동일하게 뚫림). 그리고 이건 WAF의 일이 아니라 애플리케이션 자체의 일이다. WAF가 앞단에서 걸러주더라도, 애플리케이션이 escape를 안 하면 WAF 우회 하나로 전부 터지기 때문.

### (3) CSP(Content Security Policy) — 브라우저 레벨 차단

CSP는 서버가 HTTP 응답 헤더로 "이 페이지에서 어떤 종류의 코드를 실행할지"를 브라우저에 지시하는 정책이다. 예:

```
Content-Security-Policy: default-src 'self'; script-src 'self'
```

이 설정이면 브라우저는 인라인 이벤트 핸들러(`onXXX=...`)와 `<script>` 안에 직접 쓴 JS를 모두 차단한다. 이번 랩의 공격 수단이었던 `<body onresize=print()>`는 인라인 이벤트 핸들러이므로, CSP가 제대로 걸려 있었다면 WAF를 뚫어도 브라우저가 실행을 거부해서 공격이 성립 안 됐을 것이다.

CSP는 애플리케이션이 escape를 실수해도 공격을 한 겹 더 막아주는 마지막 방어선 역할을 한다.

### 정리

방어는 겹겹이 쌓아야 한다.

- WAF만 믿는다 → 블랙리스트 우회에 뚫림
- Escape만 한다 → 개발자 실수 하나로 뚫림
- CSP만 걸어둔다 → 구형 브라우저/설정 오류 시 뚫림

**실무 권장 순서: (2) 애플리케이션 escape를 기본으로, (3) CSP를 안전망으로, (1) WAF를 선제 필터로.**

## 6. 내가 몰랐던 것 / 헷갈린 것

이번 랩에서 처음 배우거나 잘못 알고 있던 것이 많았다. 솔직히 정리한다.

### 새로 배운 개념

- **WAF가 뭔지** — 사용자 입력을 애플리케이션 앞에서 걸러주는 방어 장치. 이번 랩에서 "Tag is not allowed", "Attribute is not allowed" 메시지로 그 존재를 처음 체감했다.
- **블랙리스트 vs 화이트리스트** — 블랙리스트는 "막을 것 목록", 화이트리스트는 "허용할 것 목록". 블랙리스트는 빠진 이름 하나만 있어도 뚫린다는 걸 이번에 배웠다.
- **커스텀 태그** — `<xyz>` 같은 지어낸 태그도 브라우저가 "커스텀 요소"로 받아들여 DOM에 만들어준다. 글자로 버리는 줄 알았다.
- **속성(attribute)과 이벤트 핸들러 속성의 관계** — 둘이 같은 개념인 줄 알았는데, 이벤트 핸들러 속성(`onXXX=...`)은 속성의 부분집합이고 "사건 발생 시 JS를 실행"하는 특수한 종류였다.
- **트리거 개념** — 이벤트 핸들러는 그 사건이 실제로 발생해야 호출된다. `onabort`는 로딩 중단이 있어야, `onresize`는 크기 변경이 있어야. 통과했다고 다 실행되는 게 아니라는 걸 처음 깨달았다.
- **iframe** — 페이지 안에 다른 페이지를 끼워넣는 태그. iframe의 크기를 바꾸면 안쪽 페이지의 body도 같이 리사이즈된다는 성질을 처음 알았다. 이게 이번 랩 공격의 핵심이었다.
- **fetch, encodeURIComponent** — 브라우저 콘솔에서 JS로 HTTP 요청을 자동 전송하고, 특수문자를 URL-safe한 `%XX` 형태로 인코딩하는 API. Burp 없이 전수조사를 직접 짜본 건 처음이었다.
- **Burp 프록시** — 내 브라우저와 서버 사이에 Burp가 중간자(man-in-the-middle)로 끼어들어 모든 요청/응답을 가로채는 개념. "프록시를 설정한다"의 의미를 처음 이해했다.
- **exploit server** — PortSwigger가 공격자에게 빌려주는 함정 페이지 호스팅 서버. 왜 필요한지도 처음엔 전혀 몰랐다.
- **로그에서 IP 바뀌는 것 = 공격 성공 증거** — 내 IP가 아닌 피해자 IP(10.0.4.229, user-agent "Victim")로 요청이 찍히는 게 "피해자가 함정에 걸렸다"의 증거라는 걸 배웠다.

### 틀리게 알고 있던 것

- **Reflected와 Stored 차이를 몰랐다.** 둘 다 "서버에 저장되고 피해자가 접속하면 터진다"로 뭉뚱그려 이해하고 있었다. 실제로는 Reflected는 저장 없이 요청에 담긴 입력이 그 요청의 응답에만 반사되므로, 피해자가 악성 URL로 요청을 보내게 유도해야 한다. 그래서 exploit server가 필요하다는 것도 그제서야 이해됐다.
- **"WAF 통과 = 공격 성공"인 줄 알았다.** 통과한 `onabort`를 넣었는데 실행이 안 돼서 당황했다. 이벤트 핸들러는 그 사건이 발생해야 실행된다는 걸, 실패하고서야 깨달았다.
- **처음에 `URL()` 같은 JS 함수 문법을 iframe src에 넣으려고 했다.** HTML 속성에는 함수 문법이 안 먹히고 그냥 주소 문자열이어야 한다는 걸 몰랐다.

### 앞으로의 과제

- CSP가 뭔지 들어만 봤지 설정 방법을 모른다 → 따로 공부 필요.
- Burp Intruder의 다른 공격 모드(Cluster bomb, Pitchfork 등) 차이를 아직 모른다.
