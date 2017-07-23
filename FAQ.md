# 1. 移动端答卷页面乱码

在windows平台，如果出现移动端答卷页面出现乱码，如图

<img alt="移动端－乱码图" width="150" src="http://file.diaowen.net/images/git/C8776C7FC77AF4E9C8B1B8AEA42D940E.jpg" />

## 解决办法：

到tomcat安装路径/bin/catalina.bat，在第二行加上 

> set JAVA_OPTS=-Dfile.encoding=UTF-8

如图 ：
<img alt="移动端－乱码修改" width="300" src="http://file.diaowen.net/images/git/9F56B2E8-DE80-47DB-81DA-2F342139BC98.png" />