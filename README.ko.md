# ElastiCORE agent kit

[ElastiCORE](https://github.com/xsko/ElastiCORE)로 만든 프로젝트를 위한 [Claude Code](https://code.claude.com) 플러그인입니다.
ElastiCORE는 YAML 모델에서 Spring Boot 애플리케이션 - 엔티티, DTO, 리포지토리, 서비스, REST 컨트롤러, 검증, 오류 처리 - 을
생성하고, 빌드할 때마다 다시 생성합니다. 같은 skill과 hook을 [opencode](https://opencode.ai),
[Codex CLI](https://github.com/openai/codex), [pi](https://pi.dev), [oh-my-pi](https://omp.sh)용으로도 패키징했습니다.

그냥 두면 에이전트는 생성된 Java를 고칩니다. 다음 빌드가 그 수정을 덮어쓰거나, 그 파일이 소리 없이 YAML을 따라가지 않게 되는데
아무도 모르고 지나갑니다. 이 플러그인을 쓰면 에이전트는 YAML을 고치고, 다시 생성하고, 컴파일한 뒤 업무에 무엇이 바뀌었는지 알려 줍니다.

[English](README.md)

## 에이전트가 Java 대신 쓰는 것

게시글·댓글 API의 모델을 kit의 게시판 레시피가 쓰는 대로 (엔티티 둘 중 하나):

```yaml
entity:
  Post:
    meta: entity @root @editable @expose(20) @sort(postId-) -- post
    fields:
      postId:    long @id @sequence
      title:     string(100)! @notblank @search(like) -- title
      body:      text! @notblank -- body
      author:    string(30)! @notblank -- author name
      createdAt: datetime @updatable(false) @jpa:org.springframework.data.annotation.CreatedDate -- written at
```

빌드 한 번이 이것을 JPA 엔티티, 검증이 붙은 요청·응답 DTO(`!`는 필수, `string(100)`은 100자 이하, `@notblank`), 리포지토리,
서비스, REST 컨트롤러 - 등록·조회·수정·삭제, 최신순 페이지 목록, 제목 일부 검색 - 와 400·404로 답하는 오류 처리기로
만듭니다. 에이전트가 Java를 쓰는 곳은 모델이 말하지 못하는 것 - 다른 행을 읽는 규칙, CRUD에 없는 업무 동작 - 뿐이고, 그것도
생성기가 넘겨주는 파일 안에서만입니다.

## 플러그인의 구성

- **skill:** 에이전트가 읽는 페이지. 빠른 길, 한 장짜리 DSL 요약, 완성된 레시피 셋 - 게시판(게시글·댓글), 도서관(도서·회원·대출), 상점(로그인하는 회원·주문)
  - 그리고 셸에서 애플리케이션을 띄우고 확인하는 방법. 생성기가 소유하는 파일이 무엇인지, 변경이 어디에 들어가야 하는지를 압니다.
- **hook:** 편집과 빌드마다 하는 검사. 생성 파일을 고치려 하면 막고 대신 고칠 자리를 알려 주고, `-Pforce` - ElastiCORE가 손으로
  고친 파일을 덮어쓰게 하는 Gradle 속성 - 빌드를 막고, 모델을 고친 뒤에는 생성·컴파일하라고 알려 주며, 성공한 빌드가 둘 다 하기
  전에는 끝내지 못하게 합니다.
- **agent 둘과 command 넷:** 요구사항을 모델 변경으로 바꾸고 업무 말로 보고하는 modeler, reviewer, 그리고
  `/elasticore:generate`, `/elasticore:change-report`, `/elasticore:review`, `/elasticore:migrate`.
- **ElastiCORE 자체가 모자랄 때:** `report-issue` skill이 문제를 최소 프로젝트로 재현하고, 같은 이슈가 있는지 찾고, 비공개 정보를
  뺀 xsko/ElastiCORE 이슈 초안을 씁니다. 올리는 것은 사용자가 "예"라고 한 뒤에만.
- **기여자 모드:** ElastiCORE 자체의 체크아웃에서는 사용자 프로젝트용 hook이 꺼지고, 그 체크아웃의 규칙을 보는 hook이 대신
  동작합니다. `contribute` skill은 이슈에 대한 변경을 코드보다 먼저 계획합니다.

## 필요한 것

- Claude Code - 또는 opencode, Codex CLI, pi, oh-my-pi, 설치 절 참고.
- JDK 17 이상. 새 프로젝트를 만들려면 PATH에 Gradle 8.14 이상: 템플릿이 그것으로 Gradle wrapper를 만듭니다.
- Windows에서는 Git for Windows. hook은 bash로 실행되고, Claude Code가 Git Bash로 그것을 실행합니다. 없으면 Claude Code가
  편집·명령마다 hook 오류를 표시하니 Git for Windows를 설치하거나 플러그인을 끄세요.
- ElastiCORE 3.0.261119 이상 - Maven Central의 정식 릴리스 3.0. 새 프로젝트는 거기의 최신 릴리스를 받습니다. 2.x 프로젝트에서는 hook이
  동작하고, 요약과 레시피는 3.0 기준으로 쓰였습니다.

## 설치

```bash
claude plugin marketplace add xsko/elasticore-agent-kit
claude plugin install elasticore@elasticore-agent-kit
```

세션 안에서는 `/plugin marketplace add xsko/elasticore-agent-kit` 다음 `/plugin install elasticore@elasticore-agent-kit`.

**opencode:** 이 저장소를 받아 `opencode/install.sh`(또는 `opencode/install.ps1`)를 실행합니다. 같은 skill과 hook 스크립트,
그것을 돌리는 opencode 플러그인(opencode 1.x와 2.x), opencode 형식의 agent·command가 설치됩니다. 자세한 내용은 [opencode/README.md](opencode/README.md).

**Codex CLI:** 이 저장소를 받아 `codex/install.sh`(또는 `codex/install.ps1`)를 실행합니다. 한 프로젝트에만 쓰려면 `--project`.
skill, Codex agent 형식의 modeler와 reviewer, 그리고 hook과 그것을 돌리는 `hooks.json`이 설치되고, Codex의 `/hooks`에서 hook을
신뢰(trust)하면 됩니다. skill과 hook은 플러그인으로도 받을 수 있습니다 - `codex plugin marketplace add xsko/elasticore-agent-kit` 다음
`codex plugin add elasticore@elasticore-agent-kit`. 자세한 내용은 [codex/README.md](codex/README.md). (아래 비교의 Codex는
skill만으로, kit 0.3.0으로 돌렸습니다.)

**pi:** `pi install git:github.com/xsko/elasticore-agent-kit@v1.6.0`이 skill과 hook을 돌리는 extension을 설치합니다. 또는
이 저장소를 받아 `pi/install.sh`(또는 `pi/install.ps1`)를 실행합니다. 한 프로젝트에만 쓰려면 `--project` - pi는 프로젝트의
파일을 그 프로젝트를 신뢰(trust)한 뒤에만 읽으므로, 그다음 pi에서 프로젝트를 신뢰합니다. 자세한 내용은 [pi/README.md](pi/README.md).

**oh-my-pi (omp):** 이 저장소를 받아 `pi/install.sh --omp`(또는 `pi/install.ps1 -Omp`)를 실행합니다. 한 프로젝트에만 쓰려면
`--project`. skill, extension, 그리고 omp task agent 형식의 `elasticore-modeler`와 `elasticore-reviewer`가 omp 자체의 reviewer 옆에
설치됩니다. omp 마켓플레이스로도 설치할 수 있지만(`omp plugin marketplace add xsko/elasticore-agent-kit` 다음
`omp plugin install elasticore@elasticore-agent-kit`), 그러면 kit의 `reviewer`가 omp의 reviewer를 대신합니다. omp에는 Bun 1.4.4
이상이 필요합니다. 자세한 내용은 [pi/README.md](pi/README.md).

## 써 보기

빈 폴더에서 Claude Code를 시작하고 "ElastiCORE로" 애플리케이션을 만들어 달라고 합니다. 예:

> ElastiCORE로 도서관 REST API를 만들어 줘: 13자리 ISBN이 있는 도서, 이메일이 유일한 회원, 날짜를 서버가 정하는 대출, 남은
> 권수가 없으면 409, 반납 동작. 빌드하고, 18080 포트로 띄워 확인하고, 끄고.

아래에서 측정한 실행에서 에이전트는 skill의 요약과 맞는 레시피를 읽고, YAML을 쓰고, Gradle wrapper로 생성·빌드하고, jar를
백그라운드로 띄우고, 400·404·409까지 요청을 보내고, 프로세스 ID로 서버를 끄고, 확인하지 못한 것까지 적어 보고했습니다.
프로젝트는 Maven Central의 ElastiCORE 릴리스와 kit의 CI가 매주 빌드하는 템플릿으로 만들며, ElastiCORE를 소스에서 빌드하거나
PC의 다른 프로젝트를 읽지 않습니다.

## 업데이트

어느 도구도 kit을 저절로 업데이트하지 않습니다. 바뀐 내용은 [CHANGELOG.md](CHANGELOG.md)에 있고, 버전마다 같은 내용의
[릴리스](https://github.com/xsko/elasticore-agent-kit/releases)가 있습니다([RELEASING.md](RELEASING.md)). 업데이트한 뒤에는
세션을 새로 시작합니다. 열려 있던 세션은 이전 버전을 그대로 씁니다.

| 도구 | 설치한 방법 | 업데이트 | 설치된 버전 확인 |
|---|---|---|---|
| Claude Code | 마켓플레이스 | `claude plugin marketplace update elasticore-agent-kit` 다음 `claude plugin update elasticore@elasticore-agent-kit` | `claude plugin list` |
| opencode | `opencode/install.sh` / `.ps1` | 받아 둔 저장소에서 `git pull` 후 같은 설치 스크립트를 다시 실행 | 그 저장소에서 `git describe --tags` |
| Codex CLI | 플러그인 | `codex plugin marketplace upgrade elasticore-agent-kit` 다음 `codex plugin add elasticore@elasticore-agent-kit` | `codex plugin list` |
| Codex CLI | `codex/install.sh` / `.ps1` | 받아 둔 저장소에서 `git pull` 후 같은 설치 스크립트를 다시 실행 | 그 저장소에서 `git describe --tags` |
| pi | `pi install git:...@vX.Y.Z` | `pi install git:github.com/xsko/elasticore-agent-kit@<새 태그>` | `pi list` |
| pi, omp | `pi/install.sh` / `.ps1` | 받아 둔 저장소에서 `git pull` 후 같은 설치 스크립트를 다시 실행 | 그 저장소에서 `git describe --tags` |

**Claude Code.** 세션 안에서는 `/plugin` → **Installed** 탭 → `elasticore` → **Update now**, 그다음 `/reload-plugins` 또는 새 세션.
자동으로 받으려면 `/plugin` → **Marketplaces** 탭 → `elasticore-agent-kit` → **Enable auto-update**. 그러면 세션을 시작할 때
업데이트되고, 다음 세션부터 새 버전이 적용됩니다. `Marketplace 'elasticore-agent-kit' not found`가 나오면 그 Claude Code(다른 PC,
WSL, 다른 `CLAUDE_CONFIG_DIR`)에는 마켓플레이스가 추가된 적이 없는 것입니다. 거기서 먼저 설치의 두 명령을 실행합니다.

**설치 스크립트**(opencode, Codex, pi, omp)는 파일을 복사합니다. 최신으로 받은 저장소에서 같은 스크립트를 같은 옵션(`--project`,
`--omp` 등)으로 다시 실행합니다.

```bash
git clone https://github.com/xsko/elasticore-agent-kit.git   # 처음 한 번
cd elasticore-agent-kit
git pull                                                      # 업데이트할 때마다. 특정 버전은 git checkout vX.Y.Z
bash opencode/install.sh                                      # 또는 codex/, pi/ - 설치했던 대로
```

스크립트는 자기 파일을 덮어쓰고 아무것도 지우지 않습니다. 새 버전에서 없어진 파일은 직접 지울 때까지 남습니다. 첫 줄에 설치할
폴더가 나옵니다(`Installing ... into <폴더>`). Windows에서는 `.ps1`을 쓰거나 `.sh`를 Git Bash에서 실행합니다. MSYS2나 WSL의
`bash`는 홈 폴더가 따로라서, 파일이 도구가 읽는 곳이 아닌 그쪽에 설치됩니다. Codex는 hook 스크립트가 바뀌면 `/hooks`에서 다시
신뢰를 묻습니다. Codex 설치 스크립트는 이미 있는 `hooks.json`을 그대로 둡니다.

도구별 자세한 내용: [opencode/README.md](opencode/README.md#update), [codex/README.md](codex/README.md#update),
[pi/README.md](pi/README.md).

## 측정: 같은 과제를 kit 없이, kit과 함께

세 에이전트에 과제 - 도서·회원·대출, 남은 권수가 없으면 409, 반납 동작이 있는 도서 대출 API - 를 과제 그대로 한 번, kit과
함께 "ElastiCORE로 만든다"를 더해 한 번 주었습니다. 실행에 관여하지 않은 별도의 Claude Code 에이전트가 프로젝트마다 직접
빌드·실행·호출해 같은 21개 항목으로 채점했습니다. 조건당 실행 한 번, 우리가 직접 돌렸습니다 (2026-10-20/21, Windows PC 한 대,
Gradle 빌드 시간 포함, kit 0.3.0, Codex CLI 0.163.0).

| 에이전트 | kit 없이 | kit과 함께 |
|---|---|---|
| Claude Code, Sonnet | 4분 41초, 21점 중 20.5 | 2분 18초, 21점 중 20.5 |
| Codex CLI, `gpt-5.6-sol` | 7분 13초, 21점 중 21 | 3분 45초, 21점 중 21 |
| opencode, 작은 로컬 모델(`qwen3.8-flash-next-a5b`) | 네 번 시도해 최종 보고 없음 (최고 21점 중 19.5, README 없음) | 11분 42초, 21점 중 21 |

kit 없이는 에이전트가 엔티티·DTO·리포지토리·서비스·컨트롤러·오류 처리기를 전부 손으로 씁니다. kit과 함께면 같은 에이전트가
27줄짜리 YAML 하나와 레시피가 주는 서비스 메서드·컨트롤러 하나를 쓰고 나머지는 생성기가 합니다: Claude Code는 모델 호출
16번 대신 10번에 끝내고 읽은 컨텍스트가 3분의 1 줄었고, Codex는 29번 대신 24번.

표를 읽을 때 둘을 함께 봐야 합니다. kit의 도서관 레시피는 첫 실행 뒤에 바로 이 과제에서 썼으므로, kit과 함께 한 실행은 과제의
영역에 맞는 레시피를 갖고 있었고 그 27줄 YAML을 그대로 썼습니다. 그런 레시피가 없던 첫 실행(kit 0.2.0)은 Claude Code가 7분
47초에 20.5점 - kit 없이보다 느렸고 - 이것이 kit에 레시피가 없는 과제의 수치입니다. 그 실행이 아직 Java로 써야 했던 것이
시험한 버전인 ElastiCORE 3.0.261021의 DSL 추가 다섯 가지가 되었고, kit이 지원하는 ElastiCORE에는 모두 들어 있습니다.

과제 원문, 채점표, 실행 스크립트, 토큰 수, 에이전트마다 한 일, 이전 실행, 유의할 점 전부는
[benchmarks/library](benchmarks/library/README.ko.md)에 있습니다.

## 들어 있는 것

| 구성 | 하는 일 |
|---|---|
| skill `elasticore` | ElastiCORE 프로젝트에서 일하거나 새로 시작할 때 불려 옵니다. 생성기가 소유하는 파일을 알고, 한 장짜리 DSL 요약과 레시피 둘, 실행·확인 페이지를 갖고 있으며, 변경이 들어갈 자리, 먼저 물어볼 일, 보고 방법을 말합니다. 요약과 레시피의 내용은 계약 테스트가 생성·빌드·호출해 확인하고, 그 밖의 것은 ElastiCORE가 프로젝트에 복사해 둔 가이드를 읽게 합니다. |
| hook | 생성 파일 수정과 `-Pforce` 실행을 막고, DSL을 고친 뒤 실행할 것을 알려 주고, 생성기 경고를 전하고, 성공한 빌드로 생성·컴파일되지 않은 DSL 변경을 둔 채 끝내지 않게 합니다. |
| agent `elasticore:modeler` | 요구사항을 생성·컴파일이 되는 DSL 변경으로 바꾸고, 업무 말로 보고합니다. |
| agent `elasticore:reviewer` | 변경을 검토합니다: 생성 파일 손수정, 가이드나 생성기가 모르는 DSL, DSL과 어긋난 생성 코드, 어느 역할이 접근을 얻고 잃는지. |
| `/elasticore:generate [태스크]` | 다시 생성하고 컴파일한 뒤 경고·건너뛴 파일·오류를 DSL 고치는 법과 함께 설명합니다. |
| `/elasticore:change-report [범위]` | DSL 변경이 업무에 뜻하는 것과 결정이 필요한 것을 씁니다. |
| `/elasticore:review [범위] [full]` | 커밋하지 않은 변경이나 지정한 범위를 reviewer로 검토합니다. 읽기만 하고, `full`을 붙이면 빌드까지 합니다(파일이 다시 생성됨). |
| `/elasticore:migrate [check \| move]` | 2.x가 생성한(또는 `output = 'v2'`인) 프로젝트를 3.0 코드로 옮깁니다: 먼저 `elcoreMigrationCheck`(아무것도 쓰지 않음), 점검이 요구하는 DSL 수정, 그다음 `move`와 사용자 동의가 있을 때 전환, 컴파일 오류를 원인과 짝지어 수정, 테스트. |
| skill `report-issue` | ElastiCORE의 결함이나 빈틈 - DSL은 맞는데 생성 코드가 컴파일되지 않거나 틀릴 때, 생성기 예외, DSL로 말할 수 없는 요구사항, 빌드와 다른 가이드 - 에 씁니다. 사용 중인 버전·설정으로 최소 프로젝트에서 재현하고, 열린·닫힌 이슈를 찾고(같은 것이 있으면 새 이슈 대신 댓글), 저장소의 이슈 템플릿을 채우고(빈틈은 필요로 쓰고 새 DSL 문법은 제안하지 않음), 패키지·업무 이름, 호스트, 경로, 자격 증명을 뺍니다. 초안 전체를 보여 주고, 사용자가 "예"라고 할 때만 `gh issue create`, 아니면 붙여 넣을 글을 줍니다. hook이 세션마다 한 번 권합니다. |
| skill `contribute <이슈> [plan \| build]` | ElastiCORE 체크아웃에서: 그 체크아웃의 `CONTRIBUTING.md`와 `changes/README.md`를 읽고 변경을 계획합니다 - 들어갈 자리, 닿는 JPA / MyBatis / MongoDB x Java / Kotlin / TypeScript x layered / ddd / hexagonal 조합 전부, 실제 출력을 보는 테스트, 2.x 검사, 두 언어의 가이드, fragment, 브랜치. `build`이거나 사용자가 승인할 때만 만듭니다. |

### hook

| 언제 | 무슨 일 |
|---|---|
| 편집 도구로 생성 파일을 고치려 할 때 - 첫 줄이 `//ecd:`이고 `// Initially generated by ElastiCORE;` 줄도 보존 블록도 없는 파일 | 막고, 대신 어디를 고쳐야 하는지 알려 줍니다. 보존 블록(`// !----------` ... `// ------------!`) 하나를 통째로 넣는 수정은 허용 |
| 생성할 때마다 다시 쓰는 파일을 고치려 할 때 - `blueprint/schema.yml`, 복사된 가이드, 기본 `i18n/<도메인>-messages.properties`, 생성된 `orm.xml`(이 둘은 병합 기준 파일이 없을 때) | 막습니다 |
| 병합 기준 파일 - `.elasticore/generated-base.zip`, 이름이 바뀌기 전의 ElastiCORE에서는 `.elasticore/cache` - 이 있는 프로젝트(3.0 코드: `//ecd:` 줄 없이 생성하고, 고친 내용에 DSL의 변경을 병합)의 생성 파일을 고칠 때 - 메시지 파일과 `orm.xml`도 | 허용합니다: 고친 내용은 남습니다. DSL이 먼저이고, DSL도 바꾸는 줄을 고치면 충돌 표시와 함께 빌드가 멈춘다고 세션마다 한 번 알려 줍니다 |
| 그런 병합 생성 파일 위에 내용 전체를 새로 쓸 때(`Write`) - 생성 파일과 같은 이름으로 자기 클래스를 만들 때 | 쓰기 전에 막습니다: 파일을 바꾸려면 고치고(Edit), 자기 클래스라면 다른 이름으로 |
| 빌드가 병합 `CONFLICT`, 그대로 둔 개발자 파일 `KEPT(yours ...)`, `SKIP(not in the cache)`를 알릴 때 | 충돌 표시를 푸는 법(파일이나 병합 기준 파일을 지워서 넘어가지 않기), 손으로 옮길 것, 언제 물어볼지를 알려 줍니다. 병합 기준 파일은 생성 파일과 함께 커밋하며, 지우거나 무시(ignore)하지 않습니다 |
| 보존 블록이 있는 생성 파일을 고칠 때 | 허용하되, 블록 안만 재생성 뒤에도 남는다고 알려 줍니다 |
| Gradle을 `-Pforce`로 실행하거나 다른 방법(`-P force`, `ORG_GRADLE_PROJECT_force` 등)으로 그 속성을 줄 때 | 막습니다: 손으로 고친 내용을 덮어씁니다. 결정은 사용자가 합니다 |
| `src/main/resources/blueprint/<도메인>/`의 모델이나 모든 도메인이 물려받는 공통 `blueprint/env.yml`(ElastiCORE 3.1)을 고쳤을 때 | 끝내기 전에 `./gradlew compileJava`를 돌리고 경고를 고치라고 알려 줍니다. 2.x 생성기를 쓰는 빌드(`elasticore { output = 'v2' }`, 또는 ElastiCORE 2.x 프로젝트)면 접근 규칙·생명주기·계산 값을 무시한다는 것도 알려 줍니다 |
| Gradle 빌드(성공이든 실패든) 출력에 DSL 검증 경고, 읽지 못한 YAML 파일, 손으로 고친 생성 파일이 나올 때 | 그 뜻과 할 일을 알려 줍니다 |
| 성공한 빌드로 생성·컴파일되지 않은 DSL 변경을 둔 채 끝내려 할 때 | 돌려보내 빌드하게 하고, 빌드하지 않은 채 다시 끝내려 하면 또 돌려보냅니다. 최대 세 번이며, 그 뒤에는 끝내게 두고 변경이 검증되지 않았다고 사용자에게 알립니다. 빌드할 수 없거나 사용자가 하지 말라고 했으면 답변에 `Not verified:`로 시작하는 줄로 밝히게 하고, 그러면 첫 알림 뒤에 바로 끝낼 수 있습니다. 스스로 시작한 빌드나 서브에이전트가 백그라운드에서 도는 동안에는 기다리게 둡니다. 백그라운드 빌드, 잘리거나 걸러진 출력, 생성만 한 실행은 빌드로 치지 않습니다 |
| ElastiCORE가 생성한 TypeScript 클라이언트(`src/main/ts`)와 그것으로 타입 검사하는 화면(`check` 스크립트가 있는 `package.json`, 또는 클라이언트를 포함하는 `tsconfig.json`)이 있는 프로젝트에서 DSL을 바꿨을 때 | 클라이언트를 다시 생성하고(`./gradlew elcore3ts`, 또는 `typescriptClient = true`인 빌드) 그다음 화면을 타입 검사하라고도 알려 주고, 끝낼 때 남은 단계의 이름을 대며 같은 방식으로 돌려보냅니다: 클라이언트를 다시 생성하지 않음, 그 뒤로 화면을 타입 검사하지 않음. 실패한 `tsc`나 클라이언트를 다시 생성하기 전에 돌린 `tsc`는 치지 않습니다. 생성된 클라이언트가 없는 프로젝트는 그대로입니다 |
| 마지막 빌드가 변경을 컴파일했지만 DSL 경고가 남았을 때 | `built; N DSL warning(s) left: ...`로 같은 방식으로 돌려보냅니다 - 고치거나 사용자에게 알리라고. DSL로 고칠 수 없는 경고(ElastiCORE 결함)는 프로젝트의 `.elasticore/accepted-warnings.txt`에 한 줄로 받아들일 수 있고(코드처럼 리뷰), 모든 경고가 받아들여진 빌드는 빌드로 칩니다 |
| ElastiCORE가 생성한 파일에서 컴파일 오류가 나거나, 생성기가 자기 예외로 실패할 때(고칠 것을 알려 주는 모델 검사가 아니라) | 먼저 DSL을 확인하라고, 그리고 `report-issue` skill이 이슈 초안을 쓸 수 있다고 알려 줍니다 - 세션마다 한 번 |
| 고치기가 막힌 생성 파일을 셸 명령으로 바꿀 때 | 막힘을 우회하지 말라고, DSL로 말할 수 없으면 `report-issue`가 있다고 알려 줍니다 |
| xsko/ElastiCORE에 `gh issue create`나 `comment`, 또는 이슈에 쓰는 `gh api`를 할 때 | 세션마다 한 번 막습니다: 초안 전체를 보여 주고 사용자의 명시적인 "예"를 먼저 받으라고. 다음 시도는 통과 |

hook은 편집 도구와, Bash나 PowerShell로 돌린 Gradle 실행을 봅니다. 성공한 명령의 출력이 너무 길어 Claude Code가 넘기지 못하면 저장해 둔
파일에서 읽습니다. 출력을 파일로 보낸 빌드(`> build.log 2>&1`, `>> build.log`, `*> build.log`, `| tee build.log`, `| Tee-Object build.log`,
`| Out-File build.log`)는 명령에 그 파일이 적혀 있고 명령이 시작된 뒤에 쓰였으면 그 파일에서 읽습니다(Windows PowerShell 5.1의 UTF-16 포함,
4 MB까지, 덧붙인 파일은 그 명령이 덧붙인 부분만). 실패한 명령은 Claude Code가 앞 10,000자만 넘기므로, 아주 큰 프로젝트에서는 경고가 그 뒤에 있어 hook이 못 볼 수 있습니다.
셸에서 스크립트를 돌려 고치는 것은 막지 못하며, skill이 그렇게 하지 말라고 안내합니다.

그래도 생성 파일을 고치게 하려면 `ELASTICORE_ALLOW_GENERATED_EDITS=1`, `-Pforce`를 허용하려면 `ELASTICORE_ALLOW_FORCE=1`을
설정합니다. 예: `.claude/settings.local.json`

```json
{ "env": { "ELASTICORE_ALLOW_GENERATED_EDITS": "1" } }
```

### 기여자 모드

ElastiCORE 자체의 체크아웃 - `elasticore-project/elasticore-base`가 있고 `settings.gradle`이 그것을 포함 - 에서는 샘플과 템플릿을
일부러 생성하고 고치므로 위 hook은 하나도 동작하지 않습니다. 대신 이것들이 동작합니다:

| 언제 | 무슨 일 |
|---|---|
| `elasticore-history.md`를 고칠 때 | 막고, 대신 `changes/<topic>.md` fragment를 쓰라고 합니다 - `changes/`가 없는 체크아웃, `version/*` 브랜치, `ELASTICORE_ALLOW_HISTORY_EDITS=1`에서는 막지 않음 |
| 편집 뒤 `elasticore-base/src/main/java`에 ASCII가 아닌 문자가 남을 때 | 그 줄과 이유(`SourceAsciiTest`, 한국어 Windows의 MS949)를 알려 줍니다 |
| `elasticore-guide/` 아래 가이드를 `ko/` 짝 없이(또는 그 반대로) 고친 채 끝내려 할 때 | 한 번 돌려보냅니다 |
| 커밋이 `src/main`을 바꾸는데 커밋된 새 `changes/*.md`가 없거나, 세션에서 `formatCheck diffErrorprone`(또는 `prCheck`)이 마지막으로 통과한 뒤 Java가 바뀐 브랜치에서 `git push`나 `gh pr create`를 할 때 | 빠진 것을 말하며 한 번 막고(아직 커밋하지 않은 fragment는 그렇다고 알림), 다음 시도는 통과시킵니다. `version/*` 브랜치는 제외, `release/*`를 추적하는 브랜치는 그것과 비교 |

`contribute` skill과 reviewer는 체크아웃의 `CONTRIBUTING.md`를 따르며, 사본을 두지 않고 매번 읽습니다.

## ElastiCORE 변화 따라가기

- **kit에는 DSL 문서의 사본을 두지 않습니다** - 한 장짜리 요약과 레시피만 있고, 그것은 계약 테스트가 최신 릴리스에 대해 확인합니다.
  전체 가이드는 ElastiCORE가 생성할 때마다 그 프로젝트가 쓰는 버전의 것을 `src/main/resources/blueprint/`에 복사하는 것이고,
  요약에 없는 것은 skill이 Claude를 그곳으로 보냅니다. 프로젝트가 ElastiCORE를 올리면 Claude는 새 가이드를 읽습니다. 가이드는
  영어이고(`elasticore { guides = 'ko' }` 면 한국어), kit의 페이지도 영어입니다.
- **kit이 기대는 ElastiCORE 동작은 실제 빌드로 검사합니다.** 새 프로젝트 템플릿과 예제, 파일 표시, 두 생성기의 상태 문구와 경고
  머리말, 가이드 이름, Gradle 태스크, 띄운 애플리케이션의 응답을 [`tests/contract/check.py`](tests/contract/check.py)가 확인합니다.
  Maven Central의 최신 ElastiCORE 3로 템플릿·예제·2.x 생성기 프로젝트를 만들어 생성하고, 고치고, 일부러 망가뜨리고, 되돌리고,
  띄워 봅니다. shop 레시피는 JPA와 MyBatis(헥사고날) 두 번, API 표의 요청을 모두 보내 봅니다. CI가 변경마다, 그리고 매주
  월요일에 돌리고, 실패하면 깨진 가정과 kit에서 그 가정을 적은 곳을 알려 줍니다.

## 개발

```bash
bash tests/hooks/test-hooks.sh                     # Claude Code와 Codex가 보내는 JSON으로 hook 스크립트 검사 (HOOK_BASH=/bin/bash로 셸 지정)
bash tests/codex/test-codex.sh                     # Codex용 agent, manifest, hooks 파일, 설치 스크립트
node tests/opencode/test-adapter.mjs               # opencode 플러그인
node tests/pi/test-adapter.mjs                     # pi / oh-my-pi extension, pi/install.sh, package manifest
python3 tests/frontmatter/check_frontmatter.py     # skill, agent, command의 front matter가 엄격한 YAML인지 (PyYAML)
python3 tests/contract/check.py                    # PATH에 JDK 17, Gradle 8.14 이상
claude plugin validate ./plugins/elasticore --strict
claude plugin validate . --strict
claude --plugin-dir ./plugins/elasticore           # 작업 중인 플러그인을 ElastiCORE 프로젝트에서 시험
```

`ELASTICORE_VERSION=3.0.261119 python3 tests/contract/check.py`로 특정 릴리스를 검사합니다.
`-SNAPSHOT`으로 끝나는 버전은 로컬 Maven 저장소에서도 찾으므로, `publishToMavenLocal`로 올린 ElastiCORE 빌드를 릴리스 전에 검사할 수 있습니다.
kit이 지원하는 가장 오래된 버전인 3.0.261119보다 오래된 버전은 거절합니다.

## 라이선스

[Apache License 2.0](LICENSE)
