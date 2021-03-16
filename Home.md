
annotation用法：#
1）使用元注解：@Retention(生命周期，包含源码，字节码，虚拟机)，@Target(作用目标，类，方法，属性等)，@Inherited(是否可以被继承)，@Documented
2)  使用方法，参数 + 方法名（）的格式作为属性，可以设置默认值，default，当不设置默认值的时候，使用注解时，必须赋值
3） 当属性名是 value时，赋值时，可以不用写 value = “”，

反射
