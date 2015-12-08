Welcome to the Zabbix wiki!
3.2 MÔ HÌNH THỰC NGHIỆM
 
Hình 3-1: Mô hình thực nghiệm
3.3 CÀI ĐẶT
3.3.1 Yêu cầu
3.3.1.1 Yêu cầu phần cứng:
Zabbix yêu cầu về tối thiểu về RAM là 128MB, 256MB không gian đĩa cứng. Tuy nhiên số lượng bộ nhớ đĩa yêu cầu phụ thuộc vào số lượng host và các thông số được giám  sát.
Zabbix và các dữ liệu zabbix đặc biệt yêu cầu tài nguyên CPU đáng kể phụ thuộc vào các tham số được giám sát.	
3.3.1.2 Yêu cầu phần mềm:
Cần một số packet sau:
-	zlib-devel
-	mysql-server
-	mysql-devel (for MySQL support)
-	php-mysql
-	php-gd
-	php-bcmath
-	php-mbstring
-	glibc-devel
-	curl-devel (for web monitoring)
-	libidn-devel (curl-devel might depend on it)
-	openssl-devel (curl-devel might depend on it)
-	net-snmp-devel (for SNMP support)
-	popt-devel (net-snmp-devel might depend on it)
-	rpm-devel (net-snmp-devel might depend on it)
-	OpenIPMI-devel (for IPMI support)
-	libssh2-devel (for direct SSH checks)
3.3.2 Cài đặt dịch vụ hỗ trợ
3.3.2.1 Cài đặt mysql server
Trên màn hình Console nhập lệnh để cài đặt.
	yum install mysql-server
Chọn Yes (y) trong quá trình cài đặt nếu được yêu cầu.

 
Hình 3-2: Màng hình báo cài đặt mysql thành công
Sau khi cài đặt thành công, ta tiến hành start mysql server lên:
	service mysqld start

  
Hình 3-3: khởi động MySQL

Để đổi mật khẩu của tài khoản Root quản trị Mysql server
	/usr/bin/mysqladmin -u root password ‘new-password’
Sau này, nếu muốn đăng nhập vào mysql thì dùng lệnh:
	 mysql --user=root -p
 sau đó nhập password vào.
Cấu hình để MySQl Server khởi động mỗi khi khởi động lại Server
Chkconfig mysqld on


3.3.2.1 Cài đặt apache và php
3.3.2.1.1  Cài đặt Apache
Dùng lệnh để tải gói và cài đặt.
	yum install httpd
Cấu hình Apache khởi động cùng với Server.
Sau đó khởi động Apache:
	service httpd start
Test thử quá trình cài đặt đã thành công hay chưa. Vào trình duyệt gõ http://localhost
 
Hình 3-4: Màng hình cài đặt Apache thành công
Trên CentOs, thư mục lưu trữ web mặc định của Apache được lưu ở đường dẫn /var/www/html và tệp tin cấu hình được lưu tại /etc/httpd/conf/httpd.conf. Các file cấu hình khác được lưu tại thư mục /etc/httpd/conf.d/

3.3.2.1.2  Cài đặt PHP:
Cài đặt php bằng lệnh
	yum install php
Sau đó ta khởi động lại Apache
	service httpd restart
Test xen quá trình cài module PHP đã thành công hay chưa, ta tạo 1 file info.php chứa trong /var/www/html với nội dung như sau:


	<?php
phpinfo();
?>
Mở trình duyệt và truy cập vào link http://localhost/info.php sẽ thấy kết quả như hình:
 
Hình 3-5: Màng hình  cài đặt php thành công
3.3.2.3  Hỗ trợ MySQL cho PHP5
Để hỗ trợ MySQL cho PHP5, ta cần cài đặt thêm gói php-mysql
Đánh lệnh sau để tìm các gói cần thiết
	yum search php
Ở đây mình cài các gói sau:
	yum install php-mysql php-gd php-imap php-ldap php-odbc php-pear php-xml php-xmlrpc
Sau khi cài xong, ta tiến hành khởi động lại Apache
	service httpd restart
Truy cập vào lại link http://localhost/info.php ta sẽ thấy kết quả như hình sau
 
 Hình 3-6: Màng hình báo cài đặt các gói hỗ trợ mysql thành công
3.3.3 Cài đặt Zabbix Server
3.3.1 Cài đặt Zabbix Server
Cài Zabbix Repo
Rpm  –ivh  http://repo.zabbix.com/zabbix/2.0/rhel/6/x86_64/zabbix-release-2.0-1.el6.noarch.rpm
Cài đặt Zabbix Server
yum install -y zabbix-server-mysql zabbix-web-mysql
Sau khi cài đặt xong, khởi động lại máy.
3.3.2 Cấu hình cơ sở dữ liệu
Tạo Zabbix database.
mysql –u root -p
mysql> create database zabbix character set utf8;
mysql>grant all privileges on zabbix.* to zabbix@localhost identified by ‘zabbix’;
mysql> exit
Thay zabbix bằng mật khẩu mà bạn muốn sử dụng.
cd /usr/share/doc/ zabbix-server-mysql-2.0.9/create
mysql –u root –p zabbix < schema.sql
mysql –u root –p zabbix < images.sql
mysql –u root –p zabbix < data.sql
3.3.3 Cấu hình zabbix server
vi /etc/zabbix/zabbix-server.conf
LogFile=/var/log/zabbix/zabbix_server.log
LogFileSize=0
DebugLevel=3
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=zabbix
DBPort=3306	
/etc/init.d/zabbix-server start
chkconfig zabbix-server on
3.3.4 Cấu hình zabbix web
Cấu hình PHP.
vi /etc/httpd/conf.d/zabbix.conf
php_value max_execution_time 300
php_value memory_limit 128M
php_value post_max_size 16M
php_value upload_max_filesize 2M
php_value max_input_time 300
vi /etc/php.ini
     Date.timezone  = Asia/Ho_Chi_Minh
/etc/init.d/httpd restart
Truy cập vào đường dẫn
http://IP_Zabbix_Server/zabbix
 
Hình 3-7: Welcome to Zabbix
 
 Hình 3-8: Check of pre-requistites
Nhập thông tin kết nối đến MySQL Server như các thông tin ta khai báo trong file
  /etc/zabbix/zabbix_server.conf
Database Host = localhost
Database Port = 3306 hoặc 0 ( 0 là sử dụng port mặc định)
Database Name = zabbix
Use = zabbix
Password = zabbix
Sau đó chọn Test Connection => OK => Next
 
Hình 3-9: Configure DB connection
Cấu hình Port và Tên Zabbix Server như hình dưới
 
Hình 3-10: Cấu hình port và tên Zabbix Server




Kiểm tra lại thông tin
 
Hình 3-11: Kiểm tra lại cấu hình trước khi install
Truy cập Zabbix Server http://IP_Zabbix_Server/zabbix
Username: Admin
Password: zabbix
 
Hình 3-12: Màng hình đăng nhập zabbix server
3.3.4 Cài đặt Zabbix Agent
3.3.4.1 Cài đặt Zabbix Agent trên Linux
Cài đặt Zabbix Repo
rpm -ivh http://repo.zabbix.com/zabbix/2.0/rhel/6/x86_64/zabbix-release-2.0-1.el6.noarch.rpm
Cài đặt Zabbix Agent
yum install –y zabbix-agent
Cấu hình zabbix trỏ về zabbix server
 gedit /etc/zabbix/zabbix_agentd.conf
	dòng Server= 127.0.0.1 chuyển thành IP của Zabbix Server
3.3.4.2 Cài đặt Zabbix Agent trên Windows
Tải Zabbix Agent cho bản Windows tại http://www.suiviperf.com/zabbix/old/
Chọn bản phù hợp với bản Windows và bản Zabbix Server.
Ở đây, ta chọn bản zabbix_agent-2.0.16_x86.msi
Sau khi tải về ta tiến hành cài đặt  
 
Hình 3-13: Cấu hình Ip và port cho Zabbix Agent
3.4 CẤU HÌNH
3.4.1 Giám sát window Server 2008
Tạo Host
Mở trình duyệt và tiến hành đăng nhập vào trang quản trị của Zabbix Server.
Chuyển qua Configuration –> Hosts và chọn Create Host để thêm một đối tượng được giám sát mới.
 
Hình 3-14: Tạo host
•	Name: Tên của đối tượng cần giám sát.
•	Group: Loại đối tượng (ở đây là Windows).
•	IP: Địa chỉ IP của đối tượng.
•	Connect to: Chọn hình thức mà Zabbix Server liên lạc với đối tượng (nên chọn IP).
•	Zabbix Agent Port: Cổng mà đối tượng Listen.
 
Hình 3-15:Điền thông tin host





Templates
Add 2 template SNMP OS Windows và App Zabbix Server
 
Hình 3-16: Thêm template
Tạo Screen
Vào Configuration –> Screens, để tiến hành tạo Screen tổng hợp các Graphs đã tạo. Chọn Create Screen
 

 

Hình 3-17: Thêm Screen



 
Hình 3-20: Kết quả của Screen cho host Windows
3.4.2 Giám sát Web Server
Chúng ta sẽ thực hiện giám sát một trang web để xem tình trạng hiện tại của trang web, nếu trang web có lỗi sẽ gởi mail thông báo cho người quản trị. Các bước cấu hình để giám sát một trang web như sau:  
- Thêm một host vào Zabbix server, host này không cần có địa chỉ IP: Vào Configuration | Hosts, click chọn Create Host và điền các thông số cho host như hình bên dưới
 
Hình 3-21: Thêm template

Tạo application cho host: Sau khi tạo host xong, chúng ta tiến hành tạo một application cho host. 

-	Click chọn vào link Application của host vừa tạo và click chọn Create application
-	Đặt tên cho application: Web
Tạo kịch bản cho web: Sau khi tạo xong application cho host, chúng ta tiến hành tạo một kịch bản để giám sát trang web. 
-	Trên giao diện chính của Zabbix chọn Configuation | Web | Click chọn Create scenario
-	Thiết lập các thông số cơ bản như sau:
+ Application: Chọn application chúng ta vừa tạo ở bước trước là WEB 
+ Name: Nhập tên của kịch bản web sẽ tạo. 
+ Authentication: Nếu trang web chúng ta cần chứng thực thì chọn phương thức chứng thực tương ứng. 
+ Agent: Zabbix sẽ giả lập một trình duyệt tương ứng với lựa chọn để gởi thông tin truy vấn đến web server. 
Thêm trang web để giám sát: Click nút add trong mục steps, sau đó khai báo các thuộc tính của trang web cần giám sát như sau:
+ Name: Tên của trang web, nên đặt tên gợi nhớ. 
+ URL: Nhập đúng địa chỉ của trang web cần giám sát. 
+ Required: Zabbix sẽ thực hiện truy vấn web server và so sánh kết quả trả về với chuỗi được nhập trong ô required. Nếu tìm không tìm thấy chuỗi yêu cầu thì trang web đang có lỗi. 
+ Status codes: Zabbix sẽ thực hiện so sánh code trả về từ web server với code trong ô stautus codes, nếu không trùng xem như trang web đang có lỗi. Status codes 200 có nghĩa là trang web đang hoạt động tốt. 
 
Hình 3-22: Thông tin website
Để xem tình trạng của trang web vừa giám sát, chúng ta vào Monitoring | Web | Click chọn vào tên của kịch bản của chúng ta vừa mới tạo. 
 Thông tin của trang web được giám sát hiển thị như hình bên dưới. 
 
Hình 3-23: Đồ thị tốc độ truyền tải của website

 Tiếp theo chúng ta tạo một trigger để thông báo cho người quản trị khi có sự cố xẩy ra đối với trang web. 

Để biết giá trị hiện tại của trang web đang giám sát chúng ta vào Monitoring | Latest data | click chọn WEB. Giá trị 0 cho biết trang web đang hoạt động bình thường.
•	Vào Configuation | Hosts | Click chọn Trigger tương ứng với host Web server | Click chọn Create trigger | nhập các thông số của trigger như sau:
+ Name: Tên của trigger, chúng ta sẽ sử dụng MACRO {HOSTNAME} để thông tin từ message dễ quản lý hơn khi gởi mail. 
+ Expression: Chúng ta sẽ thực hiện kiểm tra giá trị trả về của trang web cần giám sát, nếu giá trị trả về cuối cùng khác 0 trong vòng 30 giây thì thực hiện trigger.
 + Severity: Chọn mức nguy hiểm của sự kiện. 	

 
Hình 3-24: Kết quả nếu Website bị lỗi
