## 一、下载原地址

[echo-nginx-module原地址](https://github.com/openresty/echo-nginx-module)

## 二、安装方法
```
./configure --prefix=/data4/nginx/nginx --add-module=./thirdpartylib/echo-nginx-module-0.61 && make -j4 && make install
```
## 三、nignx配置

```
server{

    listen 8000;
    server_name  echo.com;

    #不添加这一行浏览器直接是下载
    default_type text/html;

    location /echo {
      echo "hello, echo_nginx_module!";
    }

    location /nginx_var {

      default_type text/plain;

      echo_status 403;
      echo "host          : $host";
      echo "content_type  : $content_type";
      echo "nginx_version : $nginx_version";
      echo "remote_addr   : $remote_addr";
      echo "remote_port   : $remote_port";
      echo "method        : $request_method";
      echo "uri           : $request_uri";
      echo "server_name   : $server_name";
    }
}

```
## 四、运行结果
```
root@100.115.138.131:/data4/nginx/nginx/sbin#curl echo.com:8000/nginx_var
host          : echo.com
content_type  : 
nginx_version : 1.16.01 echo_module_test
remote_addr   : 100.115.138.131
remote_port   : 2447
method        : GET
uri           : /nginx_var
server_name   : 100.115.138.131
root@100.115.138.131:/data4/nginx/nginx/sbin#curl echo.com:8000/echo
hello, echo_nginx_module!
root@100.115.138.131:/data4/nginx/nginx/sbin#
```

