# 실시간 협업 에디터

`WebSocket + Yjs(CRDT)` 기반의 실시간 문서 협업 예제입니다.  
여러 사용자가 같은 문서를 동시에 편집해도 상태를 동기화하고, 연결 끊김 이후 재연결 시 변경사항을 복구할 수 있도록 구성했습니다.

## 주요 기능

- 실시간 문서 동기화
- 동시 편집 충돌 자동 병합(CRDT)
- 접속자 상태 및 커서 공유(presence)
- 연결 상태 표시(online/offline/reconnecting)
- 재연결 후 동기화 복구
- 낙관적 업데이트 기반의 즉시 반응 UI

## 아키텍처 개요

1. 사용자 입력을 로컬 상태에 즉시 반영
2. 변경 내용을 Yjs operation으로 변환
3. WebSocket으로 operation 전송 및 브로드캐스트
4. 수신한 operation을 CRDT로 병합
5. 병합 결과를 UI에 재렌더링

## 기술 스택

- `React`, `TypeScript`
- `WebSocket` (`socket.io` 또는 native)
- `Yjs`, `y-websocket`
- `y-prosemirror` 또는 `y-quill`

## 프로젝트 구조 예시

```txt
src/
  components/      # 에디터/커서/상태 UI
  collaboration/   # yjs 문서, awareness, sync 로직
  socket/          # websocket 연결, room, 재연결 처리
  hooks/           # 편집/연결 상태 커스텀 훅
```

## 실행 방법

```bash
npm install
npm run dev
```

## 테스트 체크포인트

- 동일 문단 동시 편집 시 최종 문서 일치 여부
- 오프라인 편집 후 재연결 시 자동 병합 여부
- 다중 사용자 접속 시 커서/접속자 상태 동기화 여부
- 네트워크 지연 상황에서 입력 반응성 유지 여부

## 참고 문서

- 구체적인 개발 단계와 체크리스트: `realtime-collaboration-frontend-guide.md`
# WebSocket
