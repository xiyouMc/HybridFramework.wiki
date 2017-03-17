#### A、启动Hybrid
	通过H5Service提供的StartPage可直接启动某个页面。
示例：

	H5Bundle h5budle = new H5Bundle();
	Bundle bundle = new Bundle();
	bundle.put(LONG_URL,"www.baidu.com");
	bundle.put(TITLE_BAR,false);//不显示标题
	h5bundle.setBundle(bundle);
	H5Context h5context = new H5Context(this);
	h5service.startPage(h5context,h5bundle);
	
这样就可以直接启动这个页面，并且可以指定启动参数。

#### B、嵌入Hybrid
	通过H5Service提供的CreatePage我们可以直接生成一个View,可嵌入在任何页面。
	
示例:

	H5Bundle h5budle = new H5Bundle();
	Bundle bundle = new Bundle();
	bundle.put(LONG_URL,"www.baidu.com");
	bundle.put(HTITLE_BAR,false);//不显示标题
	h5bundle.setBundle(bundle);
	H5Context h5context = new H5Context(this);
	H5Page page = h5service.createPage(h5context,h5bundle);
	View view = page.getContentView();
	
	

#### C、自定义插件
	自定义插件的意思就是针对H5页面提供新的接口。

实现H5Plugin,该接口定义了`interceptEvent`、`handleEvent`、`onRelease`、`@H5ActionFilterAnnotation(actions = {H5CustomPlugin.ADD})`。

1. interceptEvent 是拦截事件，拦截事件会在事件传递过程中最先被执行到，因此一些要尽早处理的事件需要写在该方法中。
2. handleEvent 是处理事件，处理事件会在事件传递过程中最后之行，因此一些接口的处理需要定义在该函数中。
3. H5ActionFilterAnnotation 通过注解绑定事件。
4. onRelease 是内存的释放，插件中定义到的全局内存，最好放在该函数做释放

[H5CustomPlugin](https://github.com/xiyouMc/HybridFramework/blob/master/demo_android/app/src/main/java/top/alision/hybridframework/coustom/H5CustomPlugin.java)
