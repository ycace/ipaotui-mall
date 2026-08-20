

# 微信小程序-爱跑腿外卖

## 配置

### 接口域名切换, 默认为正式接口域名

```javascript
// 测试域名
wx.setStorageSync('debug', true)

// 正式域名
wx.removeStorageSync('debug')
```

修改 `debug` 后需重新编译/重启小程序，使 `app/config.js` 重新读取域名配置。

### request合法域名

```text
https://apis.map.qq.com
https://api.ipaotui.com
https://apitest.ipaotui.com
```

## 预览

### 首页

![index](/images/index.png)

### 商店详情

![shop](/images/shop.png)

### 订单列表

![order list](/images/order-list.png)

### 订单详情

![order show](/images/order-show.png)

### 我的

![mine](/images/mine.png)

### 小程序二维码

![qrcode](/images/gh_d4b22dcbcbad_430.jpg)
