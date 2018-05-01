
## Servlet json中文乱码问题 

	response.setCharacterEncoding("UTF-8");
	request.setCharacterEncoding("UTF-8");
	response.setContentType("application/json;charset=utf-8");
	PrintWriter out = resp.getWriter();

    一定要注意顺序， 编码设置一定要在  PrintWriter 对象创建 之前，否则无效！

## Servlet返回JSON格式数据

Servlet返回JSON格式的数据 
代码：
```java
response.setCharacterEncoding("UTF-8");
response.setContentType("application/json; charset=utf-8");
String jsonStr = "{\"status\":\"success\",\"site_url\":\"http://localhost\",\"site_name\":\"云南网\"}";
PrintWriter out = null;
try {
    out = response.getWriter();
    out.write(jsonStr);
} catch (IOException e) {
    e.printStackTrace();
} finally {
    if (out != null) {
        out.close();
    }
}
```

## JAVA Servlet 乱码问题解决方法

---
### 数据库入库乱码问题
- Servlet mysql 乱码示例代码

```java
//PS: 数据库连接不加  characterEncoding=utf8  则，入库的数据全部是问号  加了 characterEncoding=utf8 则是乱码
String DB_URL = "jdbc:mysql://localhost:3306/java_demo?characterEncoding=utf8&useSSL=false";

response.setContentType("text/html;charset=utf-8");
response.setCharacterEncoding("utf-8");
request.setCharacterEncoding("utf-8");

PrintWriter out = response.getWriter();

.....


```

上面代码在控制台打印出来的入库时候的数据是正常的，当是入库后且是乱码或者问号

- Servlet mysql入库乱码解决方法

```java
String DB_URL = "jdbc:mysql://localhost:3306/java_demo?characterEncoding=utf8&useSSL=false";
response.setContentType("text/html;charset=utf-8");
request.setCharacterEncoding("UTF-8");

PrintWriter out = response.getWriter();

.....

```

删除 response 的UTF-8编码设置后入库的数据正常。


-  MySQL 5.5.45+,requirements SSL connection must be established 。。。解决方法
在jdbc连接参数上面添加  useSSL=false
```java
String DB_URL = "jdbc:mysql://localhost:3306/java_demo?characterEncoding=utf8&useSSL=false";

```
### 其他乱码问题
1. 老版本的 tomcat:默认是ISO8859-1，不支持中文的，在获取request 的中文输入的时候需要使用 getBytes("UTF-8") 方法转换；
    ```java
    String name = new String(request.getParameter("name").getBytes("ISO8859-1"),"utf-8");
    ```
2. 查看tomcat的默认字符集编码方法： java.nio.charset.Charset.defaultCharset() ， 如果非UTF-8则需要使用上面的方法将默认的ISO8859-1转换为utf-8

3. 浏览器调用jsp，html等页面中文显示乱码
    ```text
        此情况需满足两个要求：
        （1）文件本身是以utf-8编辑保存的（myEclipse中在properties中鼠标右键选择utf-8）
        （2）浏览器用utf-8解析：
        (手动)==> 在浏览器中右键选择编码格式为utf-8
        (智能)==> 在文件中写入如： <meta name="content-type" content="text/html; charset=UTF-8"> 
        通过<meta>标签模拟response头，起到告诉浏览器用utf-8的编码解析
        (智能)==> response.setContentType("text/html;charset=UTF-8");
        起到告诉浏览器用utf-8的编码解析
        常用：
        <meta name="content-type" content="text/html; charset=UTF-8">或<meta charset="utf-8">
        <%@ pageEncoding="utf-8"%>
        <?xml encoding="UTF-8"?>
    ```

4. 通过浏览器调用servlet，页面显示乱码。
    Servlet乱码分为request乱码和response乱码；

5. response乱码问题 解决方法：
    ```text
    在网上很有效的解决方法是添加：
    
    response.setContentType("text/html;charset=utf-8");
    response.setCharacterEncoding("UTF-8");
    
    或者 response.setHeader("content-type","text/html;charset=UTF-8");
    
    告诉浏览器用utf-8解析。(setHeader是HttpServletResponse的方法。如果想在拦截器Filter中设置字符编码，则无此方法，因为Filter的doFilter方法的参数类型是ServletResponse)
    
    response.setContentType("text/html;charset=UTF-8"); 目的是为了告诉浏览器输出的内容和输出使用的编码，即控制浏览器用UTF-8进行解码；
    response.setCharacterEncoding("UTF-8");目的是用于response.getWriter()输出的字符流的乱码问题。如果是response.getOutputStream()是不需要此种解决方案的，因为这句话的意思是为了将response对象中的数据以UTF-8解码后的字节流发向浏览器；
    
    ```
6. request乱码问题

    使用：request.setCharacterEncoding("utf-8")
    如果无法解决，则需要查看tomcat的版本以及默认编码 

    //查看tomcat编码方法
    java.nio.charset.Charset.defaultCharset()
    //解决方法
    String usernameString = new String(username.getBytes("ISO-8859-1"),"UTF-8"); 

7. properties文件乱码

    问题描述：在使用一些类库或者框架时，为了实现页面内容国际化，需要编写对应的properties文件。而properties文件中的中文内容在显示的时候也会出现乱码。
    
    解决方法：这个乱码问题可以通过jdk中的native2ascii工具解决。使用如下命令：
    
    native2ascii   -encoding   utf-8  display.properties    display_zh_CN.properties
    
    出现乱码问题的原因是因为java编译器只能处理Latin-1或unicode编码的字符文件。

