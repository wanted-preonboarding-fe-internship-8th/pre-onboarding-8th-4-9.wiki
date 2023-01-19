## 1. Redux Toolkit 채택
### 1.1. 채택 이유
전역 상태 관리를 위해 Redux 대신 Redux Toolkit을 사용했습니다. 아래와 같은 장점이 있었습니다.
- 편리한 비동기 작업 (redux-thunk 같은 미들웨어 불필요)
- Redux 에서 권장하는 방법으로 향후 유지보수 편리
- 프로젝트 확장 용이 (RTK Query 로의 확장성)

### 1.2. Best Practice
- RTK의 createSlice API를 활용해 reducer 로직을 간소화
- 또한 extraReducers 필드 에서 비동기 작업에 따른 promise 단계별 상태를 쉽게 추적, 관리
- 예시
```ts
  extraReducers: function (builder) {
    // 전체 댓글 로딩
    builder.addCase(fetchComments.pending, (state, action) => {
      state.isLoading = true;
    });
    builder.addCase(fetchComments.fulfilled, (state, action) => {
      state.isLoading = false;
      state.data = action.payload;
    });
    builder.addCase(fetchComments.rejected, (state, action) => {
      state.isLoading = false;
      state.error = action.error;
    });
```

## 2. 관심사의 분리
### 2.1. Container/Presentational 패턴 활용
Container/Presentational 패턴을 활용하며 관심사의 분리 원칙을 실행하려 노력했습니다.
- UI와 비즈니스 로직을 분리
- 1모듈 당 1개의 책임 갖게 하기
### 2.2. best practice
- src/app : store 및 store provider 컴포넌트 배치
- src/components : UI 부분을 담당하는 presentational 컴포넌트 배치
- src/container : 내부 로직에 따라 presentational 컴포넌트에 props로 데이터를 공급하는 container 컴포넌트 배치
- src/features : 댓글 기능 관련 비동기 모듈과 slice 배치