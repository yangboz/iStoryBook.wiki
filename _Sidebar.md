![MVP](https://upload-images.jianshu.io/upload_images/210148-8dc0b66274411ee4.jpg?imageMogr2/auto-orient/)

![Lean Startup](http://52weekturnaround.com/wp-content/uploads/2014/01/lean-startup-draft-1_004.jpg)

![UserStoryMapping](https://jpattonassociates.com/wp-content/uploads/2015/01/Product-Owner-by-Jeff-Patton-3x2.jpg)

微处理架构——处理复杂事物

许多公司，比如Amazon、eBay和NetFlix，通过采用微处理结构模式解决了上述问题。其思路不是开发一个巨大的单体式的应用，而是将应用分解为小的、互相连接的微服务。

一个微服务一般完成某个特定的功能，比如游戏玩家账号管理、游戏道具管理等等。每一个微服务都是微型六角形应用，都有自己的业务逻辑和适配器。一些微服务还会发布API给其它微服务和应用客户端使用。其它微服务完成一个Web UI，运行时，每一个实例可能是一个云VM或者是Docker容器。


![ms-services](http://dockerone.com/uploads/article/20150524/0714fcab4f6d5951014e5613657c8289.png)