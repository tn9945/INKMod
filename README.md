# INKMod 통합 모드 간편설치기

Minecraft Java Edition에서 INKChat, INKFont, 한글 초성 아이템 찾기, INKBends 중 원하는 항목을 한 번에 설치할 수 있습니다.

**INKMod 3.3.0**에는 INKBends 1.4.0, INKChat 2.0.1, 한글 초성 아이템 찾기 1.1.0이 포함됩니다. INKFont도 따로 선택할 수 있습니다.

[다운로드]

[Windows용 INKMod 다운로드](https://github.com/tn9945/INKMod/releases/latest/download/INKMod_Installer.exe)

[macOS용 INKMod 다운로드](https://github.com/tn9945/INKMod/releases/latest/download/INKMod_Installer_macOS.zip)

[버전별 다운로드](https://github.com/tn9945/INKMod/releases/latest)

[수동 설치용 모드 모음](https://github.com/tn9945/INKMod/releases/latest/download/INKMod_Mods.zip)

위 주소는 업데이트 후에도 항상 최신 정식 배포 파일을 가리킵니다.

| 선택 항목 | 게임에서 사용하는 방법 |
| --- | --- |
| INKChat 한글채팅 | 채팅창에서 한글을 입력합니다. |
| INKFont | 게임의 글꼴을 바꾸는 선택형 리소스팩입니다. 처음에는 체크가 꺼져 있습니다. |
| 한글 초성 아이템 찾기 | 인벤토리나 상자 검색칸에 `ㅎㄱㅅㄱ`를 입력해 황금 사과를 찾습니다. |
| INKBends 관절 모션 | 걷기·달리기·점프·착지부터 검, 활, 석궁, 삼지창, 방패와 음식·음료까지 3인칭 관절 모션으로 표현합니다. 인크서버의 사망 시체는 서버에서 표시합니다. |

## INKBends 동작 예시

아래는 Windows용 Minecraft Java 26.3 Fabric에서 INKBends 1.3.0 개발 중에 촬영한 실제 게임 화면입니다. 정식판에서는 일부 동작이 더 부드러워졌습니다. 인크서버 대교 경기 맵의 복사본에서 플레이어 동작은 모두 갑옷을 벗은 `tn9945` 스킨으로 촬영했습니다. [최신 정식판 다운로드](https://github.com/tn9945/INKMod/releases/latest)

**걷기 · 스프린트 점프 · 착지**

![차도를 걷는 옆모습, 달리다 뛰어올라 무릎을 접는 순간, 도로에 내려서며 무릎을 굽힌 정면 모습](docs/images/inkbends-bridge-movement.png)

**검 콤보 · 활 · 방패**

![손목을 틀어 검끝이 잔상을 그리는 순간, 활시위를 당긴 양팔, 방패를 몸 앞으로 당긴 자세](docs/images/inkbends-bridge-combat.png)

<details>
<summary>달리기·수영·비행 등 이동 동작 6가지</summary>

![달리기, 달리면서 점프하는 정면 모습, 웅크려 걷기, 사다리 오르기, 수영, 크리에이티브 비행](docs/images/inkbends-bridge-travel.png)

</details>

<details>
<summary>맨손·투사체·음식·포션 동작 7가지</summary>

![맨손으로 주먹을 뻗는 모습, 석궁 장전, 삼지창 투척, 눈덩이 던지기, 날아가는 화살의 궤적](docs/images/inkbends-bridge-items.png)

![사과를 입으로 가져가는 모습과 포션 병을 들어 마시는 모습](docs/images/inkbends-bridge-use.png)

</details>

<details>
<summary>좀비·거미·늑대 등 몹 동작 11가지</summary>

![좀비의 전진, 활을 든 스켈레톤, 거미의 도약과 벽 타기, 늑대의 앉은 자세, 철 골렘의 공격](docs/images/inkbends-bridge-creatures.png)

![대교 위의 크리퍼, 주민, 마녀, 소와 수중에서 헤엄치는 오징어](docs/images/inkbends-bridge-world.png)

</details>

게임에서 **G**를 누르면 이동·전투 모션, 몹별 모션, 검기·화살 궤적을 선택할 수 있습니다. 단축키는 **설정 → 조작 → 키 설정**에서 변경하세요. 멀티플레이에서도 모드를 설치한 이용자의 화면에 표시됩니다.

## Windows에서 설치

1. Minecraft Java Edition에서 설치할 프로필을 한 번 실행하세요.
2. Windows x64용 INKMod에서 평소 사용하는 런처, 게임 버전과 프로필을 선택하세요. 목록에 없으면 **직접 선택**에서 런처의 실제 인스턴스 또는 게임 폴더를 지정하세요.
3. 원하는 항목을 체크하고 **한 번에 설치**를 누르세요. 글꼴을 바꾸려면 **INKFont 전용 폰트**도 체크하세요. Windows 설치기는 선택한 프로필의 게임을 종료한 뒤 설치합니다. 멀티플레이 접속은 이때 끊기며, 싱글플레이에서는 게임이 월드를 저장하고 종료할 때까지 기다립니다.
4. 설치가 끝나면 사용하던 런처가 열립니다. 원하는 때에 설치기가 안내한 프로필을 선택하고 **플레이**를 누르세요. 두 프로필이 같은 폴더를 사용해 구분하기 어려우면 설치기가 해당 게임을 직접 종료하도록 안내합니다.

## macOS에서 설치

1. 공식 Minecraft Launcher로 설치할 버전의 Java Edition을 한 번 실행한 뒤 게임과 런처를 완전히 종료하세요. M1 MacBook Air를 포함한 Apple Silicon Mac과 Intel Mac은 같은 설치기를 사용합니다. 설치기 자체의 최소 요구 사항은 macOS 12입니다.
2. macOS용 ZIP을 더블 클릭해 압축을 풀고 **INKMod.app**을 여세요. 공식 배포본을 받았는데 개발자 확인 메시지로 열리지 않으면 다운로드 확인 안내를 참고하세요. [다운로드 파일 확인](https://github.com/tn9945/INKMod/blob/main/docs/code-signing.md)
3. **Minecraft Launcher → 게임 버전 → fabric**을 선택하세요. Forge를 사용한다면 해당 게임 버전의 Forge 클라이언트를 먼저 설치하고 **forge**를 선택하세요. [Fabric macOS 안내](https://docs.fabricmc.net/players/installing-fabric/macos) · [Minecraft Forge](https://files.minecraftforge.net/)
4. 원하는 항목을 체크하고 **선택 항목 설치**를 누르세요. **INKFont 전용 폰트**는 독립적으로 선택할 수 있습니다. 설치가 끝나면 선택한 런처가 열립니다. 공식 런처에서는 **설치 설정**에서 `INKMod 26.3 · fabric`처럼 표시된 프로필을 선택하고 **플레이**를 누르세요. 프로필이 보이지 않으면 설치 설정에서 모드가 적용된 프로필 표시를 켜세요.
5. 공식 런처의 INKMod 프로필은 전용 게임 폴더를 사용합니다. 기존 월드는 원래 프로필에서 열 수 있습니다. 인크서버에는 **멀티플레이 → 서버 추가**에서 `inksv.kr`을 입력하세요.

Mac 공식 런처 기본 폴더는 `~/Library/Application Support/minecraft`입니다. Finder에서 **⌘⇧G**를 누르면 경로를 입력할 수 있습니다. Prism이나 CurseForge 사용자는 해당 런처에서 인스턴스를 한 번 실행한 뒤 게임과 런처를 닫고, INKMod에서 런처와 인스턴스 폴더를 선택하세요.

## 게임 버전과 모드 로더

Minecraft Java Edition 정식 버전 기준입니다. 표의 각 게임 버전과 로더에 맞는 파일을 제공합니다.

| Minecraft 정식 버전 | Fabric | Forge | 게임용 Java |
| --- | --- | --- | --- |
| 1.20.1, 1.20.2, 1.20.3, 1.20.4 | 지원 | 지원 | 17 |
| 1.20.5 | 지원 | 공식 Forge 배포 없음 | 21 |
| 1.20.6, 1.21, 1.21.1 | 지원 | 지원 | 21 |
| 1.21.2 | 지원 | 공식 Forge 배포 없음 | 21 |
| 1.21.3, 1.21.4, 1.21.5, 1.21.6, 1.21.7, 1.21.8, 1.21.9, 1.21.10, 1.21.11 | 지원 | 지원 | 21 |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | 지원 | 지원 | 25 |

표에서 지원하는 각 조합에 **INKChat·초성 찾기·INKBends**의 해당 게임·로더용 파일을 제공합니다. INKFont는 설치기에서 따로 선택할 수 있습니다. Fabric에서 INKChat은 Loader 0.16.0 이상, 초성 찾기와 INKBends는 0.19.5 이상이 필요합니다. Forge는 선택한 게임 정식판과 같은 버전을 사용하세요. [Fabric Loader](https://fabricmc.net/use/installer/) · [Minecraft Forge 버전 목록](https://files.minecraftforge.net/)

1.20.1~1.21.11에도 26.3과 같은 보폭·착지, 수영, 검 콤보와 손목 회전, 음식·음료 동작, 몹의 관절 움직임과 검·화살 궤적을 적용했습니다. 게임 버전과 리소스팩에 따라 손에 든 아이템의 위치나 궤적 끝이 조금씩 다를 수 있습니다. 특히 1.20.1~1.21.4에서는 음식·음료와 검의 기본 크기를 기준으로 위치를 맞춥니다.

## 런처별 설치 방법

| 런처·클라이언트 | Windows | macOS |
| --- | --- | --- |
| 공식 Minecraft Launcher | 설치기에서 게임 버전과 Fabric 또는 Forge 선택 | Fabric은 전용 프로필 생성. Forge는 같은 버전의 Forge 클라이언트를 먼저 설치 |
| Prism Launcher | 설치기에서 Fabric·Forge 인스턴스 선택 | 설치기에서 `mmc-pack.json`이 있는 인스턴스 폴더 선택 |
| CurseForge | 설치기에서 수정 가능한 프로필 선택 | 설치기에서 수정 가능한 프로필 폴더 선택 |
| Modrinth App | 설치기에서 감지된 프로필 선택 | 해당 인스턴스 폴더를 열고 `mods`에 JAR 추가 |
| Lunar Client | 사용자 모드를 허용하는 Fabric 프로필 선택 | 수정 가능한 Lunar Fabric 프로필의 게임 폴더와 Mods 폴더를 각각 선택 |
| Feather Client | 감지된 호환 프로필 선택 또는 사용자 모드 직접 추가 | Apple Silicon용 Feather에서 지원하는 버전에 사용자 모드 직접 추가 |

런처에서 제공하는 게임 버전과 사용자 모드 허용 여부를 먼저 확인하세요. 특히 Lunar와 Feather에서는 클라이언트가 제공하는 버전과 모드 로더가 위 표와 일치해야 합니다. [Lunar 사용자 모드](https://www.lunarclient.com/news/how-to-add-your-own-mods-to-lunar-client) · [Prism 모드 관리](https://prismlauncher.org/wiki/help-pages/loader-mods/) · [CurseForge 프로필 설정](https://support.curseforge.com/support/solutions/articles/9000197148-customizing-modpacks) · [Modrinth 폴더](https://support.modrinth.com/en/articles/8797641-modrinth-app-storage-folder-location) · [Feather 다운로드](https://feathermc.com/a/)

## 직접 설치하거나 제거할 때

수동 모드 모음 ZIP을 풀고 사용 중인 게임 버전과 로더에 맞는 INKChat JAR 하나를 해당 프로필의 `mods` 폴더에 넣으세요. 초성 찾기와 INKBends는 같은 게임 버전의 `INKMod/fabric-mods` 또는 `INKMod/forge-mods`에서 선택하세요. INKFont는 Windows·macOS 간편설치기에서 제공합니다.

설치기가 활성화한 INKFont는 같은 프로필에서 체크를 해제하고 다른 항목을 설치하면 적용을 해제합니다. 팩 파일까지 제거하려면 **INKFont 전용 폰트**만 체크하고 **선택 항목 제거**를 누르세요. 이용자가 따로 추가하거나 수정한 파일은 보존합니다.

23개 게임 버전의 44개 로더 조합에 대해 모드 빌드와 대상 모델·화면 연결을 검사합니다. Windows와 Apple Silicon·Intel Mac에서는 격리된 프로필로 설치·선택 제거·되돌리기를 검사합니다. Windows 1.20.1 Fabric의 별도 월드에서도 이동·점프·검 동작과 G 메뉴를 확인했습니다. 위의 촬영 환경은 Windows 26.3 Fabric이며, 개별 서드파티 런처의 모드팩 구성에 따라 결과가 달라질 수 있습니다.

[INKChat 한글 입력 안내](https://github.com/tn9945/INKChat) · [다운로드 파일과 개인정보 안내](docs/code-signing.md) · [인크서버 카페](https://cafe.naver.com/inkmcpc)
