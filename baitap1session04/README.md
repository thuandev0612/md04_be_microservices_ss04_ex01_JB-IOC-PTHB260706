# Bài 1 · Session 04 — Eureka Discovery Server

Project Gradle `discovery-server` chạy một Service Registry độc lập tại **[http://localhost:8761/](http://localhost:8761/)**. Khi Product Service đăng ký, Eureka lưu tên dịch vụ và địa chỉ của từng instance. Sau này, Order Service có thể tra tên Product Service rồi gửi yêu cầu trực tiếp đến địa chỉ nhận được. Bài này chỉ khởi động registry nên danh sách service ban đầu trống.

## Chạy trên máy

1. Mở thư mục chứa `settings.gradle` trong IntelliJ IDEA. Chọn **JDK 21** cho Project SDK và Gradle JVM, sau đó nạp project Gradle.
2. Chạy hàm `main` của `DiscoveryServerApplication` và chờ log xuất hiện dòng `Started DiscoveryServerApplication`.
3. Mở [Eureka Dashboard](http://localhost:8761/). Mục **System Status** hiển thị trạng thái server. Mục **Instances currently registered with Eureka** hiển thị **No instances available** khi chưa có client đăng ký.

Cũng có thể mở PowerShell tại thư mục bài, đặt `JAVA_HOME` trỏ tới JDK 21 rồi chạy bằng Gradle Wrapper:

```powershell
.\gradlew.bat bootRun
```

Nếu Dashboard đã chạy trên cổng 8761, hãy mở đường dẫn trên để xem ngay. Mỗi lần chỉ cần chạy một tiến trình server trên cổng này. Với lệnh `bootRun`, nhấn `Ctrl+C` trong terminal để dừng.

## Cấu hình trong bài

| Vị trí | Cấu hình và tác dụng |
| --- | --- |
| `settings.gradle` | Đặt tên project là `discovery-server`. |
| `build.gradle` | Dùng Spring Boot **4.0.3**, quản lý phiên bản Spring Cloud bằng BOM **2025.1.1** và thêm `org.springframework.cloud:spring-cloud-starter-netflix-eureka-server`. |
| `DiscoveryServerApplication.java` | `@EnableEurekaServer` bật chức năng Service Registry khi Spring Boot khởi động. |
| `application.properties` | `server.port=8761` đặt cổng Dashboard. `eureka.client.register-with-eureka=false` tắt tự đăng ký. `eureka.client.fetch-registry=false` tắt việc tải registry từ một Eureka Server khác. |

## Kiểm tra kết quả

Mở Dashboard hoặc đọc danh sách ứng dụng đang đăng ký bằng PowerShell:

```powershell
curl.exe -i http://localhost:8761/
curl.exe -i -H "Accept: application/json" http://localhost:8761/eureka/apps
```

Dashboard trả **HTTP 200** với nội dung HTML. API registry trả **HTTP 200** với mảng `applications.application` rỗng khi chưa chạy Customer, Product và Order.

![Dashboard của discovery-server trên cổng 8761 khi chưa có service đăng ký](docs/eureka-dashboard.png)

Phiên bản Spring Boot, Spring Cloud và các thuộc tính Eureka trong bài được đối chiếu với [build.gradle của giảng viên](https://github.com/huongcaoha/MicroService_Session03/blob/1a48bbdbfc8ab35d4e94c6c6eca75f2a5de0e280/build.gradle) và [application.properties của giảng viên](https://github.com/huongcaoha/MicroService_Session03/blob/1a48bbdbfc8ab35d4e94c6c6eca75f2a5de0e280/application.properties).
