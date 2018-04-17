# zajax

## introduction
用 Promise 封装的微信请求工具

## usage
### 通用
``` javascript
  var data = {
    haha: 'heihei',
    active: true
  }

  zajax({
    url: '/api/heihei',
    data:,
    method: 'POST',
  })
  .then(res => {
    // 处理返回值
    // ...
  })
  .catch(err => {
    // 捕获异常
    // ...    
  })
```
### GET
``` javascript
  zajax
    .get('/api/haha', data)
    .then(...)
    .catch(...)

  zajax
    .get('/api/haha?key=value')
    .then(...)
    .catch(...)
```

### POST
``` javascript
  var data = {
    key0: 'val0',
    key1: 'val1' 
  }

  zajax
    .post('/api/haha?key=value', data)
    .then(...)
    .catch(...)
```

### 微信原生 uploadFile
``` javascript
  var data = {
    path: 'filePath', // 从 wx.chooseImage 中获取
    key0: 'val0',
    key1: 'val1' 
  }

  zajax
    .upload('/api/upload', data)
    .then(...)
    .catch(...)
```