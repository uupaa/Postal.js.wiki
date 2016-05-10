
Postal.js はメッセージの送信により、オブジェクトを疎結合にする仕組みを提供します。  
よく似た仕組みには Observer パターンや Pub/Sub パターンなどが存在します。

## 密結合と疎結合
システムを構成する部品同士が複雑に絡み合い、固着した状態を **密結合** と呼びます。  
反対に、各部品が互いの存在をそれほど意識せず、フレキシブルに機能する状態を **疎結合** と呼びます。

### 密結合なシステムから疎結合なシステムへ

密結合のシステムを図式すると、  
3〜4個の中心的なオブジェクトから周囲のオブジェクトに、多くの交差する線が引かれてしまいます。  
このようなシステムは時間と共に線が増え、メンテナンスも難しくなります。

メソッドを直接呼び出している部分をメッセージの送信に置き換え、  
オブジェクトが互いの存在を強く意識せずに済む状態にできれば、  
システムをフレキシブルで、部品の入れ替えが可能な状態に維持できます。

### 郵便配達の流れを模倣したAPIセット

Postal のメッセージを配達する流れは、実際の郵便配達の流れと一緒です。

1. 郵便局に受取人の住所を登録します
2. 宛先が書かれた封筒を用意します
3. 封筒にメッセージを入れて投函します
4. 宛先にメッセージが届きます

これを Postal で実装すると、以下のようになります。

```js
// メッセージを受け取るオブジェクト( receiver )を用意します。
var receiver = {
        inbox: function(message, param1, param2) {
            console.log("message: " + message); // 4. 宛先にメッセージが届きます
            return "world";
        }
    };

var postal = new Postal();                  // 郵便局(Postal)を作成します
postal.register(receiver);                  // 1. 郵便局(Postal)に受取人(receiver)を登録します

var envelope = postal.to(receiver);         // 2. 宛先が書かれた封筒(Envelope)を用意します
var resultObject = envelope.send("hello");  // 3. 封筒にメッセージ("hello")を入れて投函(send)します
```

resultObject は、receiver.inbox() の実行結果が格納されたオブジェクトです、  
resultObject からメッセージの送信結果を取得できます。

```js
var receiverID = postal.id(receiver);       // receiver の ID を取得する

resultValue = resultObject[receiverID];     // ID で戻り値を検索
console.log( resultValue );                 // -> "world"
```

### Postal のメリット

Postal のメリットは以下になります。デメリットは特にありません。

- メッセージを使ったゆるい規約に基づいてシステムを拡張できます
- 相手の状態をあまり意識せず、とりあえずメッセージを投げられます
- 同期, 非同期でメッセージを簡単に投げられます
    - 同期メッセージなら戻り値も得られます
- メッセージと共に可変長の引数を渡せます
