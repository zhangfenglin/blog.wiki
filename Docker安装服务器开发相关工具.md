1. MySQL安装
```
docker pull mysql:5.7
docker run -d --name mysql -v /data/mysql:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=****** -p 3306:3306 mysql:5.7
```