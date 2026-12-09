# Alone Or Together

Unity와 Photon PUN으로 만든 2인 협동 3D 멀티플레이 플랫폼 게임입니다. 팀 프로젝트이며, 이 문서는 그중 제가 맡은 플레이어·아이템·공통 매니저·협동 차량 코드를 중심으로 설명합니다.

[![Alone Or Together 플레이 영상](https://img.youtube.com/vi/gvBp5dKf-1s/0.jpg)](https://www.youtube.com/watch?v=gvBp5dKf-1s)

## 목차

- [프로젝트 개요](#프로젝트-개요)
- [담당 범위](#담당-범위)
- [사용 기술](#사용-기술)
- [클래스 구조 UML](#클래스-구조-uml)
- [기능 상세](#기능-상세)
- [실행 및 저장소 안내](#실행-및-저장소-안내)

## 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 개발 형태 | 팀 프로젝트 — 프로그래머 4명 (코드의 `@author` 표기 기준) |
| 내 역할 | 플레이어(이동·입력·카메라·그래플링 훅), 아이템, 공통 매니저, 발사체 풀, 2인 협동 차량 |
| 담당 개발자 | 유원석 (You Won Sock) |
| GitHub | [youwonsock](https://github.com/youwonsock) |
| 이메일 | qazwsx233434@gmail.com |
| 개발 기간 | 2022.10 ~ 2023.05 |
| 프로젝트 목적 | 두 플레이어의 역할 분담과 협동 기믹을 중심으로 한 온라인 플랫폼 게임 구현 |
| 장르 | 3D Multiplayer Platformer |
| 개발 언어 / 엔진 | C# / Unity |
| 주요 기술 | Photon PUN, Unity Input System, UniTask, DOTween |
| 지원 플랫폼 | Windows |
| 플레이 영상 | [YouTube](https://www.youtube.com/watch?v=gvBp5dKf-1s) |
| 실행 파일 | [Google Drive](https://drive.google.com/file/d/1AwyvXkEYygXMgfZHVrXq-GjrmRQxMoTE/view?usp=drive_link) |

게임의 실행 흐름은 다음과 같습니다.

1. Photon에 접속해 방을 만들거나 입장하고, 대기실에서 두 플레이어가 준비합니다.
2. 로컬 플레이어의 입력이 이동, 카메라, 상호작용, 그래플링 훅으로 전달됩니다.
3. RPC와 상태 직렬화로 플레이어와 협동 콘텐츠의 상태를 상대 클라이언트와 맞춥니다.
4. 아이템, 퍼즐, 이동 플랫폼, 차량처럼 두 플레이어가 함께 풀어야 하는 스테이지를 진행합니다.

## 담당 범위

이 저장소에는 팀 전체의 C# 스크립트 111개가 들어 있습니다. 각 파일 머리말의 작성자 표기로 담당을 구분했고, 제 표기(`yws`, `YWS`, `유원석`)가 있는 파일은 29개입니다.

### 직접 구현한 부분

| 영역 | 파일 | 내용 |
| --- | --- | --- |
| 플레이어 | [`Player`](Script/Player/Player.cs), [`Movement`](Script/Player/Movement.cs), [`P_Input`](Script/Player/P_Input.cs), [`PlayerCamera`](Script/Player/PlayerCamera.cs), [`PlayerClothes`](Script/Player/PlayerClothes.cs) | 이동·점프, 입력 수집, 1·3인칭 카메라, 위치·회전 직렬화와 체력·리스폰 RPC |
| 그래플링 훅 | [`GrapplingHook`](Script/Player/GrapplingHook.cs) | 목표 판정, Hook·Swing 동작, 상태 RPC (로프 출렁임 계산 `Spring`은 외부 공개 코드) |
| 아이템 | [`Item`](Script/Item/Item.cs), [`JumpItem`](Script/Item/JumpItem.cs), [`SaveItem`](Script/Item/SaveItem.cs), [`Inventory`](Script/Player/Inventory.cs) | 획득·사용 흐름, 점프 아이템, 리스폰 지점 저장 |
| 공통 매니저 | [`GameManager`](Script/Manager/GameManager.cs), [`UpdateManager`](Script/Manager/UpdateManager.cs), [`AudioManager`](Script/Manager/AudioManager.cs), [`ObjectPool`](Script/Manager/ObjectPool.cs), [`Singleton`](Script/Manager/Pattern/Singleton.cs) | 씬·리스폰 관리, Update 콜백 통합, 사운드, 발사체 풀 |
| 발사체 | [`Projectile`](Script/Traps/Projectile/Projectile.cs), [`ProjectileDispenser`](Script/Traps/Projectile/ProjectileDispenser.cs), [`Projectile_SO`](Script/Scriptable%20Object/Scripts/Projectile_SO.cs), [`ProjectileDispenser_SO`](Script/Scriptable%20Object/Scripts/ProjectileDispenser_SO.cs) | 발사체와 발사기, 설정 데이터 분리 |
| 2인 협동 차량 | [`Car_Together`](Script/Scene/Stage02/Car_Together.cs), [`Car_Controller_Ver2`](Script/Scene/Stage02/Car_Controller_Ver2.cs), [`Car_Health`](Script/Scene/Stage02/Car_Health.cs) | 탑승·하차, 좌석별 조작 분담, 조향 동기화 (차량 물리는 외부 공개 스크립트 기반) |
| 플랫폼 탑승 | [`PlatformAttach`](Script/Platform/PlatformAttach.cs) | 탑승한 플레이어와 플랫폼의 부모 관계를 RPC로 동기화 |
| 인터페이스 | [`Script/Interface`](Script/Interface) (`IActivable`, `IChangeView`, `IDamageAble`, `IInput`, `IChangeCarSpeed`) | 기능 사이의 연결 지점 |

[`Elevator_View`](Script/Scene/Stage02/Elevator_View.cs)는 팀원과 함께 작성했습니다.

### 팀원이 구현한 부분

아래 기능은 게임 흐름을 설명하려고 이 문서에 등장하지만 제 구현이 아닙니다.

| 영역 | 위치 |
| --- | --- |
| Photon 접속·방·대기실 | [`Script/Photon Server`](Script/Photon%20Server) (`Connect`, `CreateAndJoin`, `Waiting_Room`) |
| 스테이지 2 기믹, 첫 차량 컨트롤러 | [`Script/Scene/Stage02`](Script/Scene/Stage02) (`Car_Controller`, `Lever`, `Position_Switch` 등) |
| 웨이포인트 플랫폼, 스테이지 1 퍼즐 미션 | [`WaypointMoving`](Script/Platform/WaypointMoving.cs), [`Script/Scene/Stage01`](Script/Scene/Stage01) |
| UI, 트랩, 엔딩·크레딧 | [`Script/UI`](Script/UI), [`Script/Traps`](Script/Traps), [`Script/Scene/Ending`](Script/Scene/Ending) |

## 사용 기술

- **Unity / C#:** MonoBehaviour 컴포넌트 구조입니다. 공통 기능은 인터페이스와 매니저로 분리했고, 스크립트는 `AloneOrTogether.asmdef` 어셈블리 하나로 관리합니다.
- **Photon PUN:** `PhotonView`, RPC, `IPunObservable`로 플레이어 행동, 그래플링 상태, 차량과 플랫폼 상태를 동기화합니다.
- **Unity Input System:** `P_Input`이 입력을 모아 상태로 바꾸고, 행동 로직은 그 상태만 읽습니다.
- **UniTask / DOTween:** UniTask는 그래플링 이동과 사운드 반환처럼 시간이 걸리는 작업에 씁니다. DOTween은 팀원이 구현한 웨이포인트 플랫폼 이동에 쓰입니다.

## 클래스 구조 UML

전체 클래스 구조 원본은 [`UML.plantuml`](UML.plantuml)에 있습니다. 아래 그림은 제가 맡은 플레이어 중심의 핵심 관계만 추린 것입니다.

<img src="Docs/Images/core-player-uml.svg" alt="Alone Or Together 핵심 플레이어 클래스 UML" width="90%">

- `Player` → `Movement`, `P_Input`, `PlayerCamera`, `Inventory`, `GrapplingHook`
- `Player` → `IPunObservable`로 위치와 회전을 직렬화
- `GrapplingHook` → 목표 판정, 이동·스윙 처리, 로프 표현, RPC 동기화
- `ProjectileDispenser` → `Projectile_SO`, `ObjectPool`, `Projectile`
- `GameManager`, `UpdateManager`, `AudioManager` → 전역 게임 흐름과 공통 서비스

## 기능 상세

절 제목 옆에 담당 여부를 적었습니다.

### 플레이어 이동·입력·카메라 (담당)

로컬 플레이어의 이동, 시점, 점프, 상호작용 입력을 기능별 컴포넌트로 전달합니다.

- [`P_Input`](Script/Player/P_Input.cs)이 Input System 콜백에서 이동, 시점, 점프, 달리기, 상호작용 입력을 모읍니다.
- [`Movement`](Script/Player/Movement.cs)가 걷기·달리기 속도, 회전 보간, 중력, 2단 점프를 처리합니다.
- [`PlayerCamera`](Script/Player/PlayerCamera.cs)와 `IChangeView` 인터페이스로 1인칭·3인칭 전환을 구성합니다.
- [`Player`](Script/Player/Player.cs)가 `IPunObservable`로 위치와 회전을 보내고, 체력과 리스폰은 RPC로 맞춥니다.

![플레이어 이동 및 카메라](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/628e45a4-5e3c-47d4-9773-8e81139389fc)

### 그래플링 훅 (담당)

목표 지점으로 빠르게 이동하거나 로프에 매달려 스윙하는 액션입니다. 코드는 [`GrapplingHook.cs`](Script/Player/GrapplingHook.cs)에 있습니다.

- Raycast로 사거리 안의 목표 지점을 판정합니다.
- 목표 지점으로 끌려가는 Hook 동작과 로프에 매달리는 Swing 동작을 나눴습니다.
- 발사와 종료 상태를 RPC(`SyncState`)로 상대 클라이언트에 전달합니다.
- 로프는 LineRenderer로 그립니다. 출렁임을 계산하는 `Spring` 클래스는 외부에 공개된 그래플링 로프 코드를 가져온 것입니다(코드 주석에 원본 스크립트 이름 `GrapplingRope_MLab`이 남아 있습니다).
- 씬마다 그래플링 거리를 다르게 설정합니다.

![그래플링 훅 이동](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/4c8290b5-d915-4a7c-acd4-e9a375d676b4)

![그래플링 훅 스윙](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/2ce471ad-daf5-4fd0-b09b-686c64e3a057)

### 아이템과 세이브 지점 (담당)

플레이어가 아이템을 얻어 쓰고, 진행 중에 리스폰 지점을 바꿀 수 있습니다.

- 공통 [`Item`](Script/Item/Item.cs) 클래스가 획득과 활성 상태 변경 흐름을 정합니다.
- 로컬 소유 플레이어의 충돌만 획득으로 처리합니다.
- [`JumpItem`](Script/Item/JumpItem.cs)은 사용한 플레이어에게 점프 효과를 줍니다.
- [`SaveItem`](Script/Item/SaveItem.cs)은 저장 지점 오브젝트를 만들어 이후 리스폰 위치로 씁니다.

![점프 아이템](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/6385c7a1-e335-4143-bb00-8a507b7ad81c)

![세이브 아이템](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/f220a099-570c-4564-9bd3-0ae0ff54cee7)

### 중앙 Update 관리 (담당)

여러 컴포넌트에 흩어진 Update 계열 호출을 한 진입점에서 부릅니다.

- [`UpdateManager`](Script/Manager/UpdateManager.cs)가 Update, FixedUpdate, LateUpdate 이벤트를 제공합니다.
- 각 기능은 활성화될 때 콜백을 구독하고 비활성화될 때 해제합니다.

구독과 호출 흐름을 발췌한 코드입니다.

```csharp
// UpdateManager.cs
private static event Action OnUpdate;

public static void SubscribeToUpdate(Action callback)
{
    OnUpdate += callback;
}

public static void UnsubscribeFromUpdate(Action callback)
{
    OnUpdate -= callback;
}

void Update()
{
    if (OnUpdate != null)
        OnUpdate.Invoke();
}

// 구독 컴포넌트의 생명주기
private void OnEnable()
{
    UpdateManager.SubscribeToUpdate(UpdateWork);
}

private void OnDisable()
{
    UpdateManager.UnsubscribeFromUpdate(UpdateWork);
}
```

### 발사체 오브젝트 풀 (담당)

반복해서 생기고 사라지는 발사체를 다시 써서 생성 비용을 줄입니다.

- 발사체 타입별 Queue를 만들고 처음에 오브젝트를 미리 준비합니다.
- 요청한 타입의 Queue가 비어 있으면 새 발사체를 만듭니다.
- 다 쓴 발사체는 비활성화해 해당 Queue로 돌려보냅니다.
- `Projectile_SO`와 `ProjectileDispenser_SO`로 발사체 설정 데이터를 분리했습니다.

대여와 반환 흐름을 [`ObjectPool.cs`](Script/Manager/ObjectPool.cs)에서 발췌한 코드입니다.

```csharp
public Projectile GetProjectile(int projectileType)
{
    if (projectileDict.TryGetValue(projectileType, out var projectileQueue))
    {
        Projectile projectile;

        if (projectileQueue.Count > 0)
            projectile = projectileQueue.Dequeue();
        else
            projectile = CreateNewProjectile(projectileType)
                .GetComponent<Projectile>();

        projectile.gameObject.SetActive(true);
        projectile.transform.SetParent(null);
        return projectile;
    }

    Debug.LogError("ObjectPool.GetProjectile() is fall");
    return null;
}

public void ReturnProjectile(Projectile projectile, int projectileType)
{
    if (projectileDict.TryGetValue(projectileType, out var projectileQueue))
    {
        projectile.gameObject.SetActive(false);
        projectile.transform.SetParent(transform);
        projectileQueue.Enqueue(projectile);
    }
    else
    {
        Debug.LogError("ObjectPool.ReturnProjectile() is fall");
    }
}
```

### 2인 협동 차량 (담당)

두 플레이어가 서로 다른 조작을 맡아야 움직이는 협동 콘텐츠입니다.

- [`Car_Together`](Script/Scene/Stage02/Car_Together.cs)가 탑승과 하차를 처리합니다. 차량의 어느 쪽에서 탔는지로 운전석과 조수석을 정합니다.
- 운전석에 탄 플레이어에게 차량 `PhotonView`의 소유권을 넘깁니다(`TransferOwnership`).
- 운전석은 전진·후진을, 조수석은 좌·우 조향을 맡습니다. 조수석의 조향 값은 RPC(`SyncSteer`)로 공유합니다.
- [`Car_Controller_Ver2`](Script/Scene/Stage02/Car_Controller_Ver2.cs)의 차량 물리(가속, 제동, 조향)는 Unity Asset Store에 무료로 공개된 차량 스크립트(제작자 Mena, 파일 머리말에 원작자 안내문이 있음)를 바탕으로 합니다. 제가 더한 것은 좌석별 입력 분담과 조향 동기화(`SyncSteer`)입니다.

![2인 협동 차량](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/4da816fa-c0e4-4141-a246-30be5f59335a)

### 네트워크 이동 플랫폼 (팀원 구현 + 탑승 동기화 담당)

움직이는 발판과 그 위의 플레이어가 두 클라이언트에서 같은 위치 관계를 유지하게 합니다.

- **팀원 구현:** [`WaypointMoving`](Script/Platform/WaypointMoving.cs)이 DOTween 웨이포인트로 이동 경로와 반복 방식을 정합니다. Master Client가 이동을 시작하고 `IPunObservable`로 활성 상태를 맞춥니다.
- **담당:** [`PlatformAttach`](Script/Platform/PlatformAttach.cs)는 트리거로 움직이는 플랫폼에 플레이어가 올라타거나 내릴 때 부모 관계를 바꾸고, 그 변경을 RPC로 모든 클라이언트에 알립니다.

![네트워크 이동 플랫폼](https://github.com/youwonsock/AOT_SourceCode/assets/46276141/2e155e7d-1078-4359-bef7-51b6a0dae4bb)

### Photon 멀티플레이 진입 흐름 (팀원 구현)

접속부터 게임 씬 진입까지의 흐름입니다. 제 코드가 이 흐름 위에서 동작하므로 참고용으로 남깁니다.

- `Connect`가 Photon 서버 접속을 시작하고, `CreateAndJoin`이 방 생성과 입장을 처리합니다.
- `Waiting_Room`이 참가자 상태와 게임 시작 조건을 관리합니다.

<img src="Docs/Images/photon-multiplayer-flow-uml.svg" alt="Photon 멀티플레이 진입 흐름 시퀀스 UML" width="90%">

## 실행 및 저장소 안내

이 저장소는 포트폴리오 검토용 **소스 공개 저장소**입니다. 팀 전체의 C# 스크립트와 UML만 있고, Scene, Prefab, Package 설정, 아트 에셋은 없습니다. 그래서 이 저장소만으로는 Unity Editor에서 열거나 빌드할 수 없습니다.

게임 실행본은 [Google Drive](https://drive.google.com/file/d/1AwyvXkEYygXMgfZHVrXq-GjrmRQxMoTE/view?usp=drive_link)에서 받을 수 있고, 전체 플레이 흐름은 [YouTube 영상](https://www.youtube.com/watch?v=gvBp5dKf-1s)에서 볼 수 있습니다.

### 소스 코드 구성

- [`Script/Player`](Script/Player): 플레이어, 이동, 입력, 카메라, 인벤토리, 그래플링 훅
- [`Script/Manager`](Script/Manager): 게임, Update, 오디오, 셰이더, 오브젝트 풀 관리
- [`Script/Photon Server`](Script/Photon%20Server): 서버 접속, 방 생성·입장, 대기실, 씬 전환
- [`Script/Item`](Script/Item): 공통 아이템, 점프 아이템, 세이브 아이템
- [`Script/Platform`](Script/Platform): 웨이포인트 이동과 플랫폼 탑승
- [`Script/Scene`](Script/Scene): 스테이지별 퍼즐, 차량, 진행 콘텐츠
- [`Script/Traps`](Script/Traps): 발사체와 트랩
- [`Script/UI`](Script/UI): HUD, 인벤토리, 시점·감도·사운드 설정 UI
