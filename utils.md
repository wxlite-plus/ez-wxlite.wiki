utils顾名思义，就是一些通用方法的集合。

utils主要用于js之间共享函数，比如很常见的一个用法，数字补全两位：

```javascript
/**
 * 数字补全两位
 * @param {number} n
 */
function fix2(n) {
  return n > 9 ? n : (`0${n}`);
}
```

还有一种场景是对一个公共api进行二次封装，比如`wx.showModal`，很多时候为了达到统一，设计上（比如我们设计师）会要求文本颜色与主色调保持一致，所以我们每次使用`wx.showModal`的时候还要指定`confirmColor`来覆盖“微信绿”，这时候就需要一个公共的封装来避免重复劳动：

```javascript
/**
 * 微信弹窗
 * @param {object} option
 */
function showModal(option) {
  const opt = {
    cancelColor: '#212732',
    confirmColor: '#377fee',
  };
  return wx.showModal.call(wx, Object.assign({}, option, opt));
}
```

页面调用如下：

```javascript
const { utils } = require('../../framework/index.js');

Page({
  onLoad() {
    // 使用utils.showModal来替代wx.showModal
    utils.showModal({
      success() {
        // your code
      },
    });
  },
});
```