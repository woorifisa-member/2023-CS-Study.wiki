<h2>목차</h2>

- [Commit Convention](#commit-convention)

- [Content Convention](#content-convention)

- [Issue Comment Convention](#issue-comment-convention)

<br>

# Commit Convention
add/fix : 해당주-대분류-[주제]<br>
`ex) fix : 2주차-Algorithm-[Bubble Sort]`

<br>

# Content Convention

| 상황 | 태그 | 개수 | 기타 |
|:---|:---:|:---:|:---:|
| 주제 | `#` | 1개 | |
| 목차 및 대분류 | `#` | 2개 | 번호 라벨링 |
| 소분류 | `#` | 3개 | |
| 대분류별 줄바꿈 | `<br>` | 2개 | |
| 소분류별 줄바꿈 | `<br>` | 1개 | |
<br>

**내용**
- 내용은 순서가 중요하다면 번호 라벨링, 아니면 `-`로 구분
- 강조할 단어 : `틸드 사용`
- 소스 코드 : ```틸드 3개로 감싸기```
- 이미지
    - 각 대분류별 img 폴더 생성
    - 이미지 명명 규칙 : 주제_순번.확장자
- 참조문헌
    - '[참고문헌 내용] (url)' 형식으로 달기
```
<div align='center'>   
    <img src="img/osi7_layer_2.png" width="750px">
</div>
```
<br>
<br>

# Issue Comment Convention
- 답변자는 comment 오른쪽 상단의 점 세개 클릭 후 Quote reply를 선택 후 아래와 같이 작성

## 질문
**작성자**
> @로 발표자 아이디 작성하여 태그 <br>
> [대분류-주제-발표자] <br>
> <질문> <br>
> Q. 질문 내용 <br>
<br>

**답변자**
> A. 답변 내용
<br>

## 피드백
**작성자**
> @로 발표자 아이디 작성하여 태그 <br>
> [대분류-주제-발표자] <br>
> <피드백> <br>
> - 대시로 피드백별로 구분하여 작성 <br>
<br>

**답변자**
> 피드백에 대한 의견
<br>

### 예시

- 작성자
```
@seungg-0
[Database-SQL JOIN-김승연]
<피드백>
- 초반에 A, B 두 테이블 전체를 먼저 보여주신다면, 조인 후 결과의 이해에 더욱 도움이 될 것 같아요!
```
<br>

- 답변자
```
- 피드백 감사합니다! 해당 피드백 반영해서 파일 수정하였습니다:)
```







