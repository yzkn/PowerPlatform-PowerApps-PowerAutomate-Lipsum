# PowerPlatform-PowerApps-PowerAutomate-Lipsum

Power Apps と Power Automate で実装した、ダミーテキスト (Lorem Ipsum) を取得するアプリです。

![アプリの画面](Images/App02.png)

## 前提条件

フロー `GetLipsum` は、プレミアムコネクタの HTTP を使います。Power Apps と Power Automate のプレミアムのライセンスが必要です。

インポートのときに選択する接続はありません。

## 導入

1. [Solutions/Kunado_1_1_0_0.zip](Solutions/Kunado_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートします。
2. フロー `GetLipsum` がオンになっていることを確認します。
3. アプリ `Kunado` を開きます。

## 使い方

1. [種類] で、取得する単位を選択します。
2. [数量] を入力します。[-] と [+] でも変更できます。
3. [取得] を選択します。
4. [コピー] を選択すると、結果がクリップボードにコピーされます。

[数量] は、種類ごとの範囲に自動で調整されます。

| 種類 | 範囲 | lipsum.com に渡す値 |
| :--- | :--- | :--- |
| 段落 | 1～100 | `paras` |
| 単語 | 1～5,000 | `words` |
| バイト | 27～20,000 | `bytes` |
| リスト | 1～100 | `lists` |

範囲は、このアプリで決めた値です。変更するには、`txtAmount`、`drpWhat`、`ButtonMinus`、`ButtonPlus` の式を編集します。

## 処理の流れ

```mermaid
sequenceDiagram
    participant A as アプリ (Kunado)
    participant F as フロー (GetLipsum)
    participant L as lipsum.com
    A->>F: 種類と数量
    F->>L: GET /feed/json
    L-->>F: JSON
    F-->>A: ダミーテキスト
```

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/Kunado_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `Images/App02.png` | アプリの画面 |
| `Images/App01.png` | 1.0.0.0 のアプリの画面 |
| `Images/Flow01.png` | フローの画面 |

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
