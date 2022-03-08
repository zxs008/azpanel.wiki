设置伪静态
thinkphp

网站目录 添加
/public

点击禁用函数，将 putenv 从列表中移除，还有一个 proc 开头的函数，也从列表中移除（图里标错了，就一个 proc 开头的函数）


复制如下命令，然后在 ssh 页面右键粘贴执行

yum -y install git

apt-get -y install git

cp database/azure.sql /www/backup/database

cp database/config.sql /www/backup/database

git clone https://github.com/azpanel/azpanel.git .

chmod 755 -R *

chown www -R *

composer install

填写数据库名称，然后复制生成的密码

导入数据库 先azure.sql 在config.sql

点击文件，进入网站根目录，找到 .example.env

重命名为 .env

编辑文件，填写数据库信息

建议将文件开头的 APP_DEBUG = true 改为 APP_DEBUG = false

执行添加管理员账户的命令，注意修改成你想要设置的邮箱和密码

php think createAdmin --email admin@azpanel.net --passwd loginpasswd

添加定时任务

注意修改网站目录，不要照搬
php /home/wwwroot/azpanel/think tools --action statisticsTraffic