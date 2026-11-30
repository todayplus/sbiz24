# sbiz24

SBIZ 소상공인·중소기업 지원사업 대시보드 — https://todayplus.github.io/sbiz24/

```
index.html        대시보드 — 비밀번호로 암호화된 배포본
tools/lock.mjs    잠금 빌드: 원본(index.plain.html) → 암호화된 index.html
manifest.webmanifest · sw.js · icons/   앱 설치(PWA)
```

## 비밀번호 잠금

화면 코드(공고 수집 워커 주소 포함, `<script data-lock>` 블록)를 통째로 암호화해 둔다. 저장소에는
암호문만 있고 **비밀번호는 저장소 어디에도 없다**(빌드할 때 환경 변수로만 넣음).

- 방식: gzip 압축 → AES-256-GCM, 키는 PBKDF2-SHA256 600,000회. 기업마당 대시보드(todayplus/bizinfo)와 같은 방식·같은 비밀번호.
- 처음 열면 비밀번호 화면. **이 기기에서 기억하기**(기본 체크)면 해독 키를 `localStorage`의 `sbiz.key`에 두고
  다음부터 바로 열린다. 체크를 끄면 그 탭에서만 유지. 도구 막대 **🔒 잠그기**로 키를 지우고 잠근다.
- 공고 목록·관심공고·메모·설정은 잠금과 별개로 브라우저 저장소에 그대로 유지된다. 앱(PWA)·오프라인도 동작.
- 비밀번호는 숫자 8자리라 지나가다 보는 사람은 막지만, 파일을 받아 마음먹고 대입하면 몇 시간 안에 풀릴 수 있다.
- 잠금 이전 커밋(평문 index.html)은 Git 기록에 남아 있다.

### 고칠 때 (원본은 저장소에 올리지 않음 — `.gitignore`의 `*.plain.html`)

```
# 1) index.plain.html(원본)을 고친다 — 잠금 없이 브라우저에서 바로 열어 볼 수 있음
# 2) 암호화된 배포본을 만든다
BIZ_PW=비밀번호 node tools/lock.mjs index.plain.html index.html
# 3) index.html만 올린다
```

- 결과 파일이 이미 있으면 그 salt를 다시 써서, 비밀번호가 같으면 기기에 기억된 키가 계속 맞는다.
  비밀번호를 바꿀 때는 `--new-salt`를 붙인다.
- 원본의 표시: 본 스크립트는 `<script data-lock>`, 잠그기 버튼 자리는 도구 막대의 `<!--LOCK-BUTTON-->`.
- 설치 신호(`beforeinstallprompt`)는 `<head>`의 작은 스크립트가 먼저 잡아 `window.__bip`에 둔다
  (잠금을 푸는 동안 신호가 지나가도 📲 앱 설치가 동작하도록).
