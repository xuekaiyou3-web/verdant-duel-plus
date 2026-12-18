# Verdant Duel Plus（本地扩展版）

单文件零依赖卡牌对战，浏览器打开 `index.html` 即可离线玩。未提交 make.fun、未推 GitHub，等小安确认。

## 内容
- 30 张卡池，含 15 张新卡；新关键词：亡语 / 连击 / 圣盾（另有嘲讽/迅捷/吸血/战吼）
- 双英雄：花园守护者（Bloom 回血）/ 荆棘女王（Thorn 打随从）
- 冒险模式 5 关递进，通关解锁 + 奖励三选一，进度 localStorage
- 卡组构筑：30 张、曲线统计、自动补齐、分享码导出/导入
- 三档难度、战绩统计、结算亮点、键盘操作（1-9/0 出牌、Enter 结束、P 技能）

## 迭代记录（Sol xhigh 整文件输出，妙音验收）
- 第1轮：新卡包+双英雄+冒险+构筑（675s，输出 27,258 token）
- 第2轮：AI 关键词决策、冒险奖励、分享码、视觉徽章、战绩（680s，40,281 token）
- 第3轮：难度平衡、旧卡中文化、移动端、结算亮点（1,149s，38,463 token）

## 验证
- `node --check` 语法通过
- Playwright 无头 Chromium 自动对局（构筑保存→冒险列表→选英雄→完整打完一局）：零页面报错；推荐卡组乱打 9 回合惜败（敌方剩 10 血），对局有来有回
- 截图：shot-menu / shot-builder / shot-adventure / shot-play / shot-end
- 自动测试脚本：`autotest.mjs`（需 playwright-core 路径，见文件头）
