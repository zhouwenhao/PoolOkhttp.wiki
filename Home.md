# 基于OKHTTP进行的网络封装

使用方法：
````java
UserLoginRequest request = new UserLoginRequest();
        request.setLoginName("test");
        request.setPassword("test");
        TestController.login(request, new NetCallback<UserLoginResponseData>() {
            @Override
            public void onResponse(BaseResponse response) {
                if (response.getErrCode() == NetCode.RESULT_OK){
                    UserLoginResponseData data = (UserLoginResponseData)response.getData();
                }else {
                    Toast.makeText(MainActivity.this, response.getErrMsg(), Toast.LENGTH_SHORT).show();
                }
            }
        });
````

所有的request均需要继承自BaseRequest
所有的response的data对象均需要继承自BaseInnerData

返回格式“{"errCode":0,"errMsg":"成功","data":"........."}”

所有的格式对象在data里面。

BaseApplication里面初始化：
````java
NetManager.init();
NetManager.setIp("http://192.168.40.67:8080/");
````

NetPool 实现并发请求池
NetManager实现各个接口


请根据自己项目需要进行参数格式变更。

NetCallback  请求回调