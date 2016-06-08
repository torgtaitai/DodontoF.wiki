プレイルーム関連

# createPlayRoom
部屋の作成コマンド

## 入力
* **playRoomIndex**  
作成する部屋の番号。0～最大部屋番号の値なら指定の部屋を作成。  
-1を指定した場合、サーバ側で一番小さい部屋番号で空いている部屋を返します。
* **createPassword**  
部屋の生成用のパスワード。  
サーバの設定が部屋の生成にパスワードを必要としている場合にのみ使用。  
不要な場合は省略可能。
* **playRoomName**  
部屋の名前。
* **playRoomPassword**  
部屋のログイン時に必要となるパスワード。設定しない場合は空文字。
* **chatChannelNames**  
チャットウィンドウで使用するタブ(チャンネル)の名前のリスト。
* **canUseExternalImage**  
画像として外部URLを使用するかの設定。trueの場合使用可能。
* **canVisit**  
見学可能かどうか。trueの場合見学可能。
* **gameType**  
ダイスボットで使用するゲームの種別名。
* **backgroundImage**  
隠しパラメータ。デフォルトはnull。  
画像のURLを指定することで、マップのさらに更に後ろの最背面に画像を張ることができます。
* **viewStates**  
部屋の設定。以下の値を持つハッシュ。どの項目もtrueなら該当項目をデフォルトで有効化します。
 * **isInitiativeListVisible**  
 イニシアティブ表の表示
 * **isChatPaletteVisible**  
 チャットパレットの表示
 * **isChatVisible**  
 チャットウィンドウの表示
 * **isCounterRemoconVisible**  
 カウンターリモコンの表示
 * **isDiceVisible**  
 ビジュアルダイスの表示
 * **isCardPickUpVisible**  
 カードピックアップウィンドウの表示
 * **isResourceWindowVisible**  
 リソースウィンドウの表示
 * **isSnapMovablePiece**  
 コマをマス目にくっつくようにする
 * **isRotateMarkerVisible**  
 コマの回転マーカーの表示
 * **isGridVisible**  
 マップのマス目表示
 * **isPositionVisible**  
 マップの座標表示
 * **isAdjustImageSize**  
 立ち絵のサイズの自動調整
 * **isStandingGraphicVisible**  
 立ち絵の表示
 * **isCutInVisible**  
 カットインの表示
 * **isCardHandleLogVisible**  
 カード操作履歴のログ記録
## 出力
* **resultText**  
処理が正しく行われた場合は "OK"。それ以外はエラー文字を返します。
* **playRoomIndex**  
入力のplayRoomIndexを-1にした場合のみ。  
サーバで割り振られた部屋番号が返ります。

# changePlayRoom
部屋の情報変更コマンド
## 入力
* **playRoomName**  
部屋の名前。
* **playRoomPassword**  
部屋のログイン時に必要となるパスワード。設定しない場合は空文字。
* **chatChannelNames**  
チャットウィンドウで使用するタブ(チャンネル)の名前のリスト。
* **canUseExternalImage**  
画像として外部URLを使用するかの設定。trueの場合使用可能。
* **canVisit**  
見学可能かどうか。trueの場合見学可能。
* **gameType**  
ダイスボットで使用するゲームの種別名。
* **backgroundImage**  
隠しパラメータ。デフォルトはnull。  
画像のURLを指定することで、マップのさらに更に後ろの最背面に画像を張ることができます。
* **viewStates**  
部屋の設定。以下の値を持つハッシュ。どの項目もtrueなら該当項目をデフォルトで有効化します。
 * **isInitiativeListVisible**  
 イニシアティブ表の表示
 * **isChatPaletteVisible**  
 チャットパレットの表示
 * **isChatVisible**  
 チャットウィンドウの表示
 * **isCounterRemoconVisible**  
 カウンターリモコンの表示
 * **isDiceVisible**  
 ビジュアルダイスの表示
 * **isCardPickUpVisible**  
 カードピックアップウィンドウの表示
 * **isResourceWindowVisible**  
 リソースウィンドウの表示
 * **isSnapMovablePiece**  
 コマをマス目にくっつくようにする
 * **isRotateMarkerVisible**  
 コマの回転マーカーの表示
 * **isGridVisible**  
 マップのマス目表示
 * **isPositionVisible**  
 マップの座標表示
 * **isAdjustImageSize**  
 立ち絵のサイズの自動調整
 * **isStandingGraphicVisible**  
 立ち絵の表示
 * **isCutInVisible**  
 カットインの表示
 * **isCardHandleLogVisible**  
 カード操作履歴のログ記録

## 出力
（執筆中）

# getPlayRoomStates
複数の部屋の情報を一括で取得するコマンド

## 入力
* **minRoom**  
情報を取得する部屋の最小番号
* **maxRoom**  
情報を取得する部屋の最大番号

## 出力
* **minRoom**  
情報を取得する部屋の最小番号
入力で与えている情報ですが、管理を単純化するために戻り値にも含めています。
* **maxRoom**  
情報を取得する部屋の最大番号
* **playRoomStates**  
以下のハッシュ値の配列。
 * **passwordLockState**  
 部屋にパスワードがかかっているか。パスワードありならtrue
 * **index**  
 部屋番号（001 のような数値の3桁文字列表現）
 * **playRoomName**  
 部屋の名前。未使用の部屋の場合は"（空き部屋）"になります。
 * **lastUpdateTime**  
 部屋の最終更新日時を YYYY/MM/DD hh:mm:ss で表記。未使用なら空文字。
 * **canVisit**  
 見学可能か。trueなら可能。
 * **gameType**  
 ダイスボットのゲーム種別。
 * **loginUsers**  
 現在その部屋にログインしているユーザーの名前のリスト

# removePlayRoom
部屋の削除コマンド

## 入力
* **roomNumbers**  
削除したい部屋番号の配列
* **ignoreLoginUser**  
ログインしているユーザーがいる場合に削除するかどうか。trueなら無視して削除する。
* **password**  
部屋削除時に部屋のパスワードが必要な場合は設定。不要な場合は省略可能
* **adminPassword**  
部屋削除時のパスワードを指定する代わりに管理者パスワードを設定しておくと、強制的に部屋の削除が可能に。省略可能。
* **isForce**  
最終更新日時が一定時間を過ぎていない場合は削除はできないが、それを強制的に削除するかどうか。trueなら強制削除。
## 出力
* **deletedRoomNumbers**  
削除できた部屋の番号の配列
* **askDeleteRoomNumbers**  
ユーザーがいる部屋など削除を確認する必要のある部屋の番号の配列
* **passwordRoomNumbers**  
パスワードのかかっている部屋の番号の配列
* **errorMessages**  
失敗エラーの配列

# removeOldPlayRoom
古い部屋の一括削除コマンド

## 入力
なし。

## 出力
* **deletedRoomNumbers**  
削除できた部屋の番号の配列
* **askDeleteRoomNumbers**  
ユーザーがいる部屋など削除を確認する必要のある部屋の番号の配列
* **passwordRoomNumbers**  
パスワードのかかっている部屋の番号の配列
* **errorMessages**  
失敗エラーの配列


