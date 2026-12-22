# 台北大巨蛋裁判模擬器

開啟 `index.html` 即可遊玩。遊戲以 HTML、JavaScript 和內嵌的 Three.js r128 建立，支援 WebGL 與 Canvas 2D 相容模式，無須安裝套件。

## 操作

- 選擇本壘主審、一壘審或三壘審。按空白鍵投球，手機可用畫面按鈕。
- 主審在打者未揮棒時按 S 判好球、B 判壞球。ABS 以球體是否碰到好球帶判定。
- 壘審按 1 或 2 選擇畫面上的判決。誤判會觸發電視輔助判決，接近的判決也可能被挑戰。
- 判決結束後按 Enter 繼續。

## 守備模擬

一壘無人時，一壘手依打者慣用手調整守備位置。一壘有人且二壘空時，一壘手靠近壘包看守跑者，投球時再移向界內。一、二壘都有人時採較深站位。這些是遊戲採用的預設戰術，實際比賽會依局勢調整。

- [一壘手守備位置](https://probaseballinsider.com/baseball-instruction/first-base/first-base-positioning/)
- [一壘手看守跑者](https://probaseballinsider.com/baseball-instruction/first-base/holding-runners-on-1st-base/)
- [跑者離壘](https://probaseballinsider.com/baseball-instruction/base-running/how-to-take-a-lead-at-1st-and-2nd-base/)
- [TASO 裁判手冊](https://www.austinumpires.org/documents/TASO-Baseball%20Umpire%20Manual%20-%202nd%20edition.pdf)

Three.js 的 MIT 授權聲明保留於 HTML 內。
