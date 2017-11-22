Welcome to the mvp wiki!

1.在project的build.gradle中添加
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
2.在app的build.gradle中添加  

 dependencies {
        compile 'com.github.yuanmingsun:mvp:0.1'
   }