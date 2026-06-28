Dưới đây là khung sườn chi tiết cho bài thu hoạch của bạn. Nội dung đã được diễn đạt theo phong cách tự nhiên, mạch lạc bằng "ngôn ngữ của chính mình" (đóng vai trò là một sinh viên công nghệ), tránh copy-paste rập khuôn để bạn dễ dàng chỉnh sửa và hoàn thiện vào file Word/PDF.

# **BÀI THU HOẠCH: TỔNG QUAN VỀ WEB BACKEND VÀ FASTAPI**

## **Phần 1: Khái niệm cơ bản**

### **1\. Backend là gì?**

Nếu coi một trang web hay một ứng dụng như một nhà hàng, thì giao diện đẹp đẽ nơi khách hàng ngồi ăn chính là Frontend, còn **Backend chính là khu vực nhà bếp**.

Backend (hay còn gọi là phía máy chủ \- Server-side) là phần "chìm" của một hệ thống, nơi người dùng không thể nhìn thấy trực tiếp. Nhiệm vụ của Backend là xử lý các logic nghiệp vụ, giao tiếp với cơ sở dữ liệu (Database), xác thực người dùng và đảm bảo ứng dụng vận hành mượt mà, bảo mật. Khi bạn bấm nút "Đăng nhập" hay "Đặt hàng", chính Backend là nơi kiểm tra xem tài khoản của bạn có đúng không hoặc hàng trong kho còn hay hết.

### **2\. Client – Server là gì?**

Đây là mô hình giao tiếp cơ bản nhất của mạng Internet, hoạt động theo cơ chế **Yêu cầu – Phản hồi (Request – Response)**.

* **Client (Phía khách hàng):** Là thiết bị hoặc ứng dụng gửi yêu cầu. Ví dụ: Trình duyệt Chrome trên máy tính, app Facebook trên điện thoại của bạn.  
* **Server (Phía máy chủ):** Là một máy tính có cấu hình mạnh, luôn bật 24/7, có nhiệm vụ "lắng nghe" các yêu cầu từ Client, xử lý chúng và gửi kết quả trả về.

  ### **3\. API là gì?**

API (Application Programming Interface \- Giao diện lập trình ứng dụng) đóng vai trò như **một người bồi bàn** trong nhà hàng.

Người bồi bàn lấy thực đơn từ khách hàng (Client), mang vào bếp cho đầu bếp nấu (Server), sau khi món ăn xong thì lại bưng ra cho khách. API chính là cầu nối cho phép hai ứng dụng hoặc hai thành phần hệ thống khác nhau (như Frontend và Backend, hoặc ứng dụng của bạn với dịch vụ Google Maps) có thể nói chuyện, trao đổi dữ liệu với nhau một cách chuẩn hóa.

### **4\. JSON là gì?**

JSON (JavaScript Object Notation) là một **định dạng dữ liệu** bằng văn bản siêu gọn nhẹ, dùng để lưu trữ và trao đổi thông tin giữa Client và Server.

JSON phổ biến vì nó rất dễ đọc đối với cả con người và máy tính. Dữ liệu trong JSON được biểu diễn dưới dạng cặp khóa: giá trị (key: value) nằm trong dấu ngoặc nhọn.

* *Ví dụ thực tế:* \`\`\`json  
  {  
  "ten": "Nguyễn Văn A",  
  "msv": "B22DCCN123",  
  "chuyen\_nganh": "CNTT"  
  }  
    
*   
* 

  ## **Phần 2: Kiến thức Web cơ bản**

  ### **1\. HTTP là gì?**

HTTP (Hypertext Transfer Protocol) là **bộ quy tắc (giao thức)** chung mà cả Client và Server phải tuân theo khi truyền tải dữ liệu qua Internet. Nếu không có HTTP, Client và Server sẽ giống như hai người nói hai ngôn ngữ khác nhau, không thể hiểu nhau được. Khi bạn gõ một địa chỉ web, trình duyệt sẽ dùng giao thức này để "nói chuyện" với Server của trang web đó.

### **2\. GET / POST / PUT / DELETE dùng để làm gì?**

Đây là 4 phương thức HTTP cơ bản (thường được gọi là các hành động CRUD) dùng để thao tác với dữ liệu trên Server:

* **GET (Đọc/Lấy dữ liệu):** Dùng khi Client muốn yêu cầu Server gửi lại thông tin nào đó mà không làm thay đổi dữ liệu trên Server.  
  * *Ví dụ:* Bạn lướt xem danh sách sản phẩm trên Shopee, vào đọc một bài báo.  
* **POST (Tạo mới dữ liệu):** Dùng khi Client gửi dữ liệu mới lên Server để tạo ra một đối tượng mới.  
  * *Ví dụ:* Điền form đăng ký tài khoản mới, viết một bài đăng mới trên blog.  
* **PUT (Cập nhật dữ liệu):** Dùng khi bạn muốn thay đổi hoặc sửa đổi thông tin của một đối tượng đã tồn tại sẵn trên Server.  
  * *Ví dụ:* Thay đổi ảnh đại diện, cập nhật lại số điện thoại trong hồ sơ cá nhân.  
* **DELETE (Xóa dữ liệu):** Dùng khi Client muốn yêu cầu Server xóa bỏ hoàn toàn một dữ liệu nào đó.  
  * *Ví dụ:* Bấm xóa một bài viết cũ, hủy một đơn hàng.

  ## **Phần 3: Tìm hiểu FastAPI**

  ### **1\. FastAPI là gì?**

FastAPI là một **Web Framework hiện đại**, mã nguồn mở, được viết bằng ngôn ngữ lập trình Python để xây dựng các API. Đúng như tên gọi của nó, điểm đặc trưng lớn nhất của FastAPI là **tốc độ xử lý cực kỳ nhanh** (ngang ngửa với các framework của NodeJS hay Go) và giúp lập trình viên viết code nhanh hơn, ít lỗi hơn nhờ tận dụng các tính năng mới của Python như *Type Hints* (gợi ý kiểu dữ liệu).

### **2\. FastAPI dùng để làm gì?**

FastAPI chủ yếu được dùng để:

* Xây dựng các hệ thống Backend, các ứng dụng Web API phục vụ dữ liệu cho Frontend (Web/Mobile).  
* Làm Backend cho các ứng dụng có sử dụng Trí tuệ nhân tạo (AI) và Học máy (Machine Learning) vì nó tích hợp hoàn hảo với hệ sinh thái dữ liệu của Python.  
* Tự động tạo ra các trang tài liệu kỹ thuật cho API (Interactive API docs như Swagger UI) giúp các lập trình viên Frontend nhìn vào là biết cách kết nối ngay mà không cần viết tài liệu thủ công.

  ### **3\. FastAPI khác gì so với web framework truyền thống?**

So với các framework truyền thống của Python (như Django hay Flask), FastAPI có những điểm vượt trội rõ rệt:

| Tiêu chí | Framework truyền thống (Ví dụ: Django/Flask đời cũ) | FastAPI |
| :---- | :---- | :---- |
| **Xử lý bất đồng bộ (Async)** | Thường là đồng bộ (Synchronous), xử lý từng yêu cầu một tuần tự, dễ bị nghẽn khi có nhiều người truy cập. | Hỗ trợ **Async/Await** gốc, giúp xử lý hàng ngàn yêu cầu cùng lúc (Concurreny) mà không tốn nhiều tài nguyên. |
| **Kiểm tra dữ liệu (Validation)** | Phải viết code thủ công để kiểm tra dữ liệu đầu vào (Ví dụ: xem email có đúng định dạng không). | Tự động kiểm tra dữ liệu nhờ thư viện **Pydantic**. Nếu Client gửi sai kiểu dữ liệu, FastAPI tự trả về lỗi chi tiết. |
| **Tài liệu API (Documentation)** | Phải dùng công cụ bên thứ ba hoặc tự viết tay tài liệu hướng dẫn rất mất thời gian. | **Tự động tạo 100%** trang Swagger UI/ReDoc ngay khi viết xong code. Có thể chạy thử (test) API trực tiếp trên giao diện này. |
| **Hiệu năng (Performance)** | Ở mức trung bình. | Cực kỳ cao, thuộc top những framework nhanh nhất hiện nay của Python nhờ chạy trên nền ASGI (Uvicorn). |

