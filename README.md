# 웹페이지 번역기

웹페이지 주소를 넣으면 Google Gemini가 페이지를 직접 읽고 원하는 언어로 번역해 주는 웹사이트예요.
서버 없이 브라우저에서만 동작해서 GitHub Pages에 그대로 올릴 수 있어요.

## 쓰는 법
1. [Google AI Studio](https://aistudio.google.com/apikey)에서 API 키를 발급받아요 (무료 티어 있음).
2. 사이트 위쪽 **Gemini API 키** 칸에 붙여넣고 **저장**을 눌러요.
3. 번역할 페이지 주소와 언어를 고르고 **번역하기**를 눌러요.

## API 키는 어디에 저장되나요?
- 키는 **내 브라우저(localStorage)에만** 저장되고, 이 저장소나 다른 서버로는 보내지 않아요. Google Gemini API로만 전송돼요.
- 번역할 페이지 **주소**는 본문을 가져오기 위해 Jina Reader에 전달돼요 (키는 보내지 않아요).
- 공용 컴퓨터에서 썼다면 **삭제** 버튼으로 지워 주세요.
- 무료 티어에서 보낸 내용은 Google이 제품 개선에 쓸 수 있어요.

## 구조
- `index.html` / `style.css` — 화면
- `app.js` — [Jina Reader](https://jina.ai/reader)로 페이지 본문을 가져와 Gemini `streamGenerateContent`로 번역하고 실시간으로 보여줌. 본문을 못 가져오면 Gemini `url_context` 도구로 페이지를 직접 읽게 함

## 한계
- 로그인이 필요한 페이지, 유료 기사, 유튜브, 구글 문서는 읽을 수 없어요.
- 아주 긴 페이지는 번역이 중간에 끊길 수 있어요.
