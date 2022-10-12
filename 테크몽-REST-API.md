## APIS
<details>
    <summary>posts</summary>
<br/>

|Descriptions|Method|URI|FE/BE|
|-------|-------|------|-----|
|게시물작성|POST|/api/posts|신환수|
|게시물조회|GET|/api/posts|신환수|
|특정게시물조회|GET|/api/posts/:id|신환수|
|게시물삭제|DELETE|/api/posts/:id|신환수|
|게시물수정|PATCH|/api/posts/:id|신환수|
</details>
<details>
    <summary>auth</summary>
<br/>

|Descriptions|Method|URI|FE/BE|
|-------|-------|------|-----|
|회원가입|POST|/api/auth/register|신환수|
|로그인|POST|/api/auth/login|신환수|
|로그인확인|GET|/api/auth/check|신환수|
|로그아웃|POST|/api/auth/logout|신환수|
</details>