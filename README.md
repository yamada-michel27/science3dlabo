# Three.jsによる仮想化学実験プラットフォーム 『Science3DLabo』

## 概要
2024年、株式会社サポーターズ主催のハッカソン Vol.21に参加し、上級生3人と同級生1人の5人チームでThree.jsを用いた仮想化学実験プラットフォーム,Science3DLaboを制作しました。H(水素)と火が組み合うことで爆発したり、HとFでフッ化水素を表現した煙が起こったりと化学反応が起こるプロダクトです。
その結果、ハッカソンでは最高評価を受け、技育博に出場の機会を得ることができました。

![](img/put.png)
![](img/explosion.png)
Science3DLabo(https://science-3d-labo.vercel.app/)

[Three.jsについてはこちら](#参考)

## 執筆者
- 評価対象者:古田篤哉(山田マイケル)
GitHub(https://github.com/yamada-michel27)
X(https://x.com/yamada_michel27)

## 背景
新しい技術やインタラクティブな表現への関心、そして TypeScript を活用した開発経験を積みたいという技術的好奇心と技術力向上を目的に、Three.js の導入を決定しました。さらに、Three.js を React のコンポーネントベースの開発スタイルで扱える React Three Fiber を併用することで、より保守性の高い設計と、宣言的で直感的な 3D UI 実装が可能になりました。これらの技術選定をもとに、科学的な現象を 3D 空間上でインタラクティブに可視化するプロジェクト「Science3DLabo」の開発を開始しました。

[React Three Fiberについてはこちら](#参考)

### チーム
同級生1人が声をかけてくださり、同じ学校の上級生3名と開発することになりました。誰もThree.jsの深い見識がない中の開発からスタートしました。主に担当したのが、このプロダクトにおけるThree.jsのCanvasプロトタイプの導入から始め、オブジェクト同士の組み合わせによる衝突反応のロジック考案と実装、オブジェクト操作ロジックの考案と実装、Hooksを用いたレンダリングの工夫r、視点操作のWSAD操作での実装などのロジックのメイン部分を行いました。

## 解決手法
### ポイント1：
** 課題 **
- アプリ上でオブジェクトを動かしても、他のオブジェクトとの干渉（衝突）を検知する手段がなかった。そのため、視覚的にはオブジェクト同士が重なって見えても、アクションや反応が一切起きず、インタラクティブ性に欠けていた。
- 衝突を検知するには、毎フレームごとに他の全オブジェクトとの距離を動的に比較する必要があるが、Three.js ではそれを React の中で行う仕組みが整っていなかった。
- また、自分自身との比較を誤って行ってしまうことで、常に衝突扱いになってしまうような不具合も懸念されていた。

** 対応 **
- React Three Fiber の useFrame フックを用いて、毎フレーム、オブジェクトの状態を更新する処理を追加した。
- 全オブジェクトを格納している objectsRef: Map<number, DraggableObject> をループし、自身以外のオブジェクトとの距離を比較することで衝突を判定。

```ts
マイフレームの衝突チェック
useFrame(() => {
    // React側の内部状態（refData）に合わせて、Three.jsの3Dオブジェクトの位置を更新する処理
    if (groupRef.current) {
        groupRef.current.position.copy(refData.position);
    }

    // 衝突判定ループ：全オブジェクトを走査
    for (const obj of objectsRef.values()) {
        // 自分自身との衝突判定を避ける
        if (obj.id !== refData.id && checkCollision(refData, obj)) {
            // 衝突が検出されたらコールバックを実行
            onCollide();
        }
    }
});
```
[useFrameとは?](#useframe)

- 衝突判定の条件として、**「距離 < 2つのオブジェクトの半径の和」**という物理ベースのロジックを導入し、オブジェクトのサイズに応じて正確に接触を検知できるようにした。
- また、自分自身との比較を避けるために obj.id !== refData.id の条件を加えることで、誤検知を防止。
衝突が検出された場合には、外部に処理を委ねられるように onCollide() をコールバックとして実行し、化学反応処理をトリガーできるようにした。
```ts
const checkCollision = (objA: DraggableObject, objB: DraggableObject): boolean => {
    const radiusA = objA.radius || 1; // 半径にデフォルト値を設定
    const radiusB = objB.radius || 1;
    const distance = objA.position.distanceTo(objB.position); // 中心間の距離を計算

    // 衝突条件：距離 < 半径の和
    return distance < radiusA + radiusB;
};

```
- Three.js のオブジェクト位置とアプリ側の refData.position を copy() で同期管理
→ 描画と状態がズレることなく一致し、他の処理（保存や外部イベント連携）が正しく行えるようになった。

- ドラッグ中の状態を isDragging としてステート管理し、外部に伝達
→ onDragStateChange(true/false) によって親コンポーネントがその状態を知ることができ、UI切り替えやガイド表示等が連携可能になった。
```ts
useFrame(() => {
    // 毎フレーム、他オブジェクトと比較して衝突判定
    Array.from(objectsRef.values()).forEach((obj) => {
        if (obj.id !== refData.id && checkCollision(refData, obj)) {
            onCollide();
        }
    });
});

// 衝突判定のロジック本体
const checkCollision = (objA: DraggableObject, objB: DraggableObject): boolean => {
    const radiusA = objA.radius || 1;
    const radiusB = objB.radius || 1;
    const distance = objA.position.distanceTo(objB.position);
    return distance < radiusA + radiusB;
};
```
[該当のプルリクエスト](https://github.com/babyhonpo/science-3d-labo-v1/pull/9/files)

### ポイント2：
** 課題 **
- マウスのドラッグ方向とオブジェクトの動きが一致しない
  - カメラ視点が斜めや上方からのとき、「右にドラッグしてもオブジェクトが右に動かない」など、視覚的な違和感があった。
  - Three.jsのワールド座標に直接マウス移動量を加算していたため、画面上の操作と空間の動きがズレていた。
- カメラの向きが変わると動作が破綻する
  - カメラの角度を変えると、ドラッグ方向と実際の移動方向が噛み合わなくなる。
  - 操作が一貫しないため、ユーザーの混乱を招いていた。
- オブジェクトを自然に操作できない
  - 直感的に「右にドラッグすれば右に動く」という期待が裏切られることで、UXが悪化していた。

** 対応 **
- カメラ視点ベースのローカル軸を導入
  - カメラの前方ベクトルと上方向ベクトルを用いて、カメラから見た「右」方向を動作軸として計算。
```ts
camera.getWorldDirection(right)
right.cross(camera.up).normalize() 
// → 右方向ベクトル
```
- マウス移動量を「カメラ基準の方向ベクトル」に変換
- マウスの移動量 dx / dy を、それぞれ「カメラの右方向」「上方向」のベクトルにスケーリングして変換。
```ts
const right = new THREE.Vector3(1, 0, 0); // 右向き
const moveX = right.multiplyScalar(dx * factor) // 「右へ dx ピクセルの操作」つまり2Dの捜査情報を 3D空間の「右方向のベクトル（実際の移動距離）」に変換
const moveY = up.multiplyScalar(-dy * factor) // 画面上では 上にドラッグすると dy < 0になり、dyをマイナスにしている
```
- オブジェクトをカメラ視点に対して自然な方向へ移動
  - right + up の合成ベクトルを使って、ユーザーの視点から自然に動くように実装。
```ts
movement.addVectors(moveX, moveY)
ref.current.position.copy(movement)
```

- 再利用可能なカスタムフックとして抽象化
  - 任意のオブジェクトで簡単に使えるように、汎用性のある useDraggable フックとして定義。
```ts
// T というジェネリック型で、どんな Three.js オブジェクトにも対応できるように設計
// ref と bind() を返すだけなので、使い方も簡単で一貫性を持たせた
export function useDraggable<T extends THREE.Object3D>() {
  const ref = useRef<T>(null)
  ...
  return { ref, bind }
}
```
- useDraggable() を再利用するだけで 複数のドラッグ対象を作れる
    →これが今後の開発においてとても助かった
  
  ※bind() 
  「この要素をドラッグ可能にするイベントバインド」をまとめた関数(自作)
  コンポーネントに渡すことで、ドラッグイベントを有効にする

```ts
src\hooks\useDraggable.tsで実際に使用
const { ref, bind } = useDraggable<THREE.Group>()

  return (
    <group ref={ref} {...(bind() as
  JSX.IntrinsicElements['group'])}>
  ・・・
  )
```
[該当のプルリクエスト](https://github.com/babyhonpo/science-3d-labo-v1/pull/91/files)

## 今後の展望
- 反応が起こったり起こらなかったりすることがある(バグ)
- 実際に体験いただいたUserから操作がしずらい、どういうふうに動かすことができるかが分からない
- 学習要素かエンタメ要素、どちらかに尖らせてみるといい
- 現在のmainブランチのDraggableBase.tsxにおいて、各DraggableBaseコンポーネントが独立してuseFrame内で全オブジェクトに対して衝突判定を行っているため、n個のオブジェクトがあるとn²回の計算が発生し、処理が重くなる原因となるため、重複を回避するための順序付き比較や、空間を小さなブロックに分け、各ブロックに属するオブジェクトだけ比較するグリッド分割を取り入れる必要がある。

  [Science3DLaboのGitHub](https://github.com/babyhonpo/science-3d-labo-v1)

## 参考
### Three.jsとは
Webブラウザ上で3Dグラフィックスを簡単に描画できるJavaScriptライブラリ
WebGLの面倒な部分をラップして、簡単に3Dを描けるようにしてくれ、3Dオブジェクトの表示、カメラ操作、アニメーション（回転・移動・変形）などが可能。
ベクトル表現も可能で THREE.Vector3(x, y, z) のように表す。
meshとは、形状（ジオメトリ）と見た目（マテリアル）を持つ、描画可能な3Dオブジェクトのこと
[Three.js docs](https://threejs.org/docs/)

### React Three Fiberとは
React で Three.js を使って 3D グラフィックスを構築できるライブラリ
[React Three Fiber docs](https://r3f.docs.pmnd.rs/getting-started/introduction)

### useFrameとは
1フレームごとに呼ばれ、オブジェクトの位置や回転など、アニメーションやリアルタイム更新処理を書くのに使用することができる
```
useFrame((state, delta) => {
  meshRef.current.rotation.y += delta; 
  // 毎フレーム少しずつ回転
});
```

### refDataとは

#### 何か
ReactのuseRefで保持しているデータ（またはオブジェクトの状態）をまとめたもの。

#### 役割
前回の状態やオブジェクトの座標・回転情報などを保持しておき、必要な時にアクセスできる。

refData.position のようにして、オブジェクトの位置を直接参照・コピーが可能。

#### 特徴
Reactのrefは値を更新しても再レンダーしないため、パフォーマンスが重要な3D処理には適している。





[refDataとは]: #refDataとは
