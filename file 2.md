# IT212_SS12_HW01

## File 02: Tài liệu phân tích nghiệp vụ mở tài khoản ngân hàng trực tuyến eKYC

---

# 1. Tổng quan hệ thống

ABC Bank muốn xây dựng tính năng mở tài khoản ngân hàng trực tuyến thông qua quy trình eKYC trên ứng dụng mobile banking.

Thay vì khách hàng phải đến quầy giao dịch, hệ thống cho phép khách hàng:

* Tải app ngân hàng.
* Đăng ký thông tin cá nhân cơ bản.
* Chụp ảnh hai mặt CCCD.
* Quét khuôn mặt để kiểm tra người thật.
* Hệ thống tự động đối chiếu thông tin.
* Nếu hợp lệ, hệ thống tự động cấp số tài khoản ngân hàng.

Mục tiêu chính của dự án là **Zero manual operation**, tức là hạn chế tối đa sự can thiệp thủ công của giao dịch viên trong quá trình mở tài khoản.

---

# 2. Actors tham gia hệ thống

## 2.1. Customer

* Là khách hàng cá nhân muốn mở tài khoản ngân hàng trực tuyến.
* Thực hiện các thao tác trên app:

  * Nhập thông tin cơ bản.
  * Chụp CCCD.
  * Quét khuôn mặt.
  * Nhận kết quả mở tài khoản.

## 2.2. Mobile Banking App

* Là giao diện chính để khách hàng tương tác.
* Thu thập dữ liệu đầu vào từ khách hàng.
* Gửi thông tin về backend để xử lý.

## 2.3. eKYC System

* Xử lý ảnh CCCD.
* Trích xuất thông tin từ giấy tờ tùy thân.
* Kiểm tra tính hợp lệ của ảnh và dữ liệu.
* Thực hiện liveness check.
* Đối chiếu khuôn mặt khách hàng với ảnh trên CCCD.

## 2.4. Core Banking System

* Nhận yêu cầu tạo tài khoản mới.
* Cấp số tài khoản ngân hàng tự động nếu hồ sơ hợp lệ.
* Lưu thông tin tài khoản khách hàng.

## 2.5. Fraud Detection System

* Kiểm tra dấu hiệu gian lận.
* Phát hiện giấy tờ giả, ảnh giả, khuôn mặt không hợp lệ hoặc hành vi đáng ngờ.
* Trả về kết quả rủi ro cho hệ thống eKYC.

## 2.6. Bank Admin / Operation Staff

* Chỉ tham gia trong các trường hợp ngoại lệ.
* Có thể kiểm tra hồ sơ bị từ chối hoặc cần xác minh thêm.
* Không phải actor chính vì mục tiêu của hệ thống là Zero manual operation.

---

# 3. Business Flow

## 3.1. Luồng nghiệp vụ chính

```text
Customer
   |
   v
Tải app ABC Bank
   |
   v
Chọn chức năng mở tài khoản trực tuyến
   |
   v
Nhập thông tin cơ bản
   |
   v
Chụp ảnh mặt trước và mặt sau CCCD
   |
   v
Quét khuôn mặt / Liveness Check
   |
   v
Hệ thống trích xuất và đối chiếu dữ liệu
   |
   v
Kiểm tra rủi ro gian lận
   |
   v
Thông tin hợp lệ?
   |
   +---- Không ----> Từ chối / Yêu cầu thực hiện lại
   |
   +---- Có -------> Gửi yêu cầu tạo tài khoản sang Core Banking
                         |
                         v
                   Cấp số tài khoản tự động
                         |
                         v
                   Thông báo kết quả cho khách hàng
```

---

## 3.2. Các bước chi tiết

### Bước 1: Khách hàng tải app

* Khách hàng tải ứng dụng ABC Bank từ App Store hoặc Google Play.
* Khách hàng mở app và chọn chức năng mở tài khoản mới.

### Bước 2: Đăng ký thông tin cơ bản

Khách hàng nhập các thông tin như:

* Họ và tên.
* Số điện thoại.
* Email.
* Ngày sinh.
* Số CCCD.
* Địa chỉ liên hệ.

### Bước 3: Chụp ảnh CCCD

* Khách hàng chụp mặt trước CCCD.
* Khách hàng chụp mặt sau CCCD.
* Hệ thống kiểm tra chất lượng ảnh:

  * Ảnh rõ nét.
  * Không bị lóa.
  * Không bị cắt mất góc.
  * Không bị che thông tin.

### Bước 4: Quét khuôn mặt

* Khách hàng thực hiện liveness check.
* Hệ thống kiểm tra:

  * Người dùng có phải người thật hay không.
  * Khuôn mặt có khớp với ảnh trên CCCD hay không.

### Bước 5: Đối chiếu dữ liệu

Hệ thống tự động đối chiếu:

* Thông tin khách hàng nhập.
* Thông tin trích xuất từ CCCD.
* Kết quả nhận diện khuôn mặt.
* Kết quả kiểm tra gian lận.

### Bước 6: Cấp tài khoản

* Nếu tất cả điều kiện hợp lệ, hệ thống gửi yêu cầu tạo tài khoản sang Core Banking.
* Core Banking cấp số tài khoản mới.
* App hiển thị thông báo mở tài khoản thành công.

### Bước 7: Xử lý trường hợp không hợp lệ

Nếu hồ sơ không hợp lệ, hệ thống có thể:

* Yêu cầu khách hàng chụp lại CCCD.
* Yêu cầu quét lại khuôn mặt.
* Từ chối mở tài khoản.
* Chuyển sang trạng thái cần kiểm tra thủ công nếu rủi ro cao.

---

# 4. Functional Requirements

## FR01: Đăng ký thông tin khách hàng

* Hệ thống cho phép khách hàng nhập thông tin cá nhân cơ bản.
* Hệ thống phải kiểm tra các trường bắt buộc.
* Hệ thống phải kiểm tra định dạng số điện thoại, email và số CCCD.

## FR02: Chụp ảnh CCCD

* Hệ thống cho phép khách hàng chụp ảnh mặt trước CCCD.
* Hệ thống cho phép khách hàng chụp ảnh mặt sau CCCD.
* Hệ thống kiểm tra chất lượng ảnh trước khi gửi xử lý.

## FR03: OCR thông tin CCCD

* Hệ thống trích xuất thông tin từ ảnh CCCD.
* Các thông tin cần trích xuất gồm:

  * Họ tên.
  * Ngày sinh.
  * Số CCCD.
  * Ngày cấp.
  * Nơi cấp.
  * Địa chỉ.

## FR04: Đối chiếu thông tin

* Hệ thống đối chiếu thông tin khách hàng nhập với thông tin OCR từ CCCD.
* Nếu dữ liệu không khớp, hệ thống yêu cầu khách hàng kiểm tra lại.

## FR05: Liveness Check

* Hệ thống yêu cầu khách hàng quét khuôn mặt.
* Hệ thống kiểm tra khách hàng có phải người thật hay không.
* Hệ thống từ chối nếu phát hiện ảnh chụp, video phát lại hoặc giả mạo.

## FR06: Face Matching

* Hệ thống so khớp khuôn mặt khách hàng với ảnh trên CCCD.
* Nếu độ khớp dưới ngưỡng cho phép, hồ sơ bị từ chối hoặc yêu cầu xác minh lại.

## FR07: Fraud Detection

* Hệ thống kiểm tra dấu hiệu gian lận.
* Hệ thống phát hiện các trường hợp:

  * CCCD giả.
  * CCCD hết hạn.
  * Ảnh bị chỉnh sửa.
  * Một giấy tờ được dùng để đăng ký nhiều tài khoản bất thường.
  * Thiết bị hoặc hành vi có dấu hiệu rủi ro.

## FR08: Tạo tài khoản tự động

* Nếu hồ sơ hợp lệ, hệ thống gửi yêu cầu sang Core Banking.
* Core Banking tạo số tài khoản mới.
* Hệ thống trả kết quả về app cho khách hàng.

## FR09: Thông báo kết quả

* Hệ thống thông báo kết quả mở tài khoản cho khách hàng.
* Nếu thành công, hiển thị số tài khoản.
* Nếu thất bại, hiển thị lý do phù hợp và hướng dẫn thao tác tiếp theo.

## FR10: Lưu lịch sử xử lý

* Hệ thống lưu lại lịch sử các bước xử lý.
* Dữ liệu cần phục vụ audit, kiểm tra rủi ro và tra cứu khi có khiếu nại.

---

# 5. Non-Functional Requirements

## 5.1. Bảo mật

* Dữ liệu cá nhân và ảnh CCCD phải được mã hóa khi truyền và khi lưu trữ.
* Hệ thống phải kiểm soát quyền truy cập nghiêm ngặt.
* Chỉ các hệ thống hoặc nhân sự được phân quyền mới được xem dữ liệu eKYC.
* Hệ thống cần lưu audit log cho các thao tác nhạy cảm.
* Không được hiển thị đầy đủ thông tin nhạy cảm nếu không cần thiết.

## 5.2. Hiệu năng

* Thời gian xử lý eKYC nên đủ nhanh để khách hàng không phải chờ quá lâu.
* Các bước OCR, liveness check và face matching cần được tối ưu.
* Hệ thống cần xử lý được lượng truy cập tăng cao trong các chiến dịch mở tài khoản.

## 5.3. Tính sẵn sàng

* Hệ thống cần có độ sẵn sàng cao.
* Nếu một dịch vụ phụ như OCR hoặc face matching lỗi, hệ thống cần có cơ chế retry hoặc thông báo phù hợp.
* Không để lỗi kỹ thuật làm mất dữ liệu khách hàng đã nhập.

## 5.4. Khả năng mở rộng

* Hệ thống cần có khả năng mở rộng khi số lượng người dùng tăng.
* Các module như OCR, liveness check, fraud detection và core banking integration nên được thiết kế tách biệt.

## 5.5. Khả năng truy vết

* Mỗi hồ sơ eKYC cần có mã định danh giao dịch.
* Hệ thống cần lưu trạng thái xử lý theo từng bước.
* Có thể truy vết lý do hồ sơ được duyệt, bị từ chối hoặc cần kiểm tra thêm.

## 5.6. Trải nghiệm người dùng

* Giao diện cần đơn giản, dễ hiểu.
* Có hướng dẫn rõ khi chụp CCCD hoặc quét khuôn mặt.
* Thông báo lỗi cần cụ thể, ví dụ:

  * Ảnh bị mờ.
  * Ảnh bị lóa.
  * Không nhận diện được khuôn mặt.
  * Thông tin không khớp.

---

# 6. Assumptions

* Khách hàng sử dụng CCCD hợp lệ.
* Khách hàng có thiết bị di động có camera.
* App có quyền truy cập camera sau khi khách hàng cho phép.
* Hệ thống eKYC có khả năng OCR thông tin từ CCCD.
* Hệ thống có thể thực hiện face matching và liveness check.
* Core Banking System có API tạo tài khoản tự động.
* Một khách hàng chỉ được mở tài khoản nếu vượt qua đầy đủ kiểm tra eKYC.
* Operation Staff chỉ can thiệp trong các trường hợp ngoại lệ.

---

# 7. Business Rules

## BR01: Thông tin bắt buộc

* Khách hàng phải cung cấp đầy đủ thông tin bắt buộc.
* Không cho phép gửi hồ sơ nếu thiếu thông tin quan trọng.

## BR02: CCCD hợp lệ

* CCCD phải rõ ràng, không bị che, không bị cắt góc.
* CCCD phải còn hiệu lực.
* Số CCCD phải khớp với thông tin khách hàng nhập.

## BR03: Liveness Check bắt buộc

* Khách hàng phải vượt qua kiểm tra liveness.
* Nếu liveness check thất bại, hồ sơ không được duyệt tự động.

## BR04: Face Matching bắt buộc

* Khuôn mặt khách hàng phải khớp với ảnh trên CCCD theo ngưỡng cho phép.
* Nếu không khớp, hồ sơ bị từ chối hoặc chuyển kiểm tra thêm.

## BR05: Tự động cấp tài khoản

* Chỉ cấp số tài khoản nếu toàn bộ kiểm tra hợp lệ.
* Không cấp tài khoản nếu hồ sơ có rủi ro gian lận.

## BR06: Zero manual operation

* Hệ thống ưu tiên xử lý tự động.
* Nhân viên ngân hàng chỉ tham gia trong trường hợp ngoại lệ hoặc hồ sơ có rủi ro cao.

---

# 8. User Stories

## US01: Đăng ký mở tài khoản

* **As a** customer,
  **I want to** register my basic personal information on the mobile app,
  **So that** I can start the online account opening process.

### Acceptance Criteria

* Khách hàng nhập được các thông tin bắt buộc.
* Hệ thống kiểm tra định dạng dữ liệu.
* Hệ thống không cho tiếp tục nếu thiếu thông tin bắt buộc.

---

## US02: Chụp ảnh CCCD

* **As a** customer,
  **I want to** capture both sides of my CCCD,
  **So that** the bank can verify my identity remotely.

### Acceptance Criteria

* Khách hàng chụp được mặt trước và mặt sau CCCD.
* Hệ thống kiểm tra chất lượng ảnh.
* Hệ thống yêu cầu chụp lại nếu ảnh không đạt.

---

## US03: Quét khuôn mặt

* **As a** customer,
  **I want to** perform a liveness check,
  **So that** the bank can confirm I am a real person.

### Acceptance Criteria

* Khách hàng thực hiện được liveness check.
* Hệ thống phát hiện được trường hợp ảnh chụp hoặc video giả mạo.
* Hệ thống cho phép thử lại nếu thao tác thất bại.

---

## US04: Đối chiếu thông tin tự động

* **As an** eKYC system,
  **I want to** compare customer input with OCR data from CCCD,
  **So that** I can verify the consistency of the customer profile.

### Acceptance Criteria

* Hệ thống trích xuất được thông tin từ CCCD.
* Hệ thống so sánh với thông tin khách hàng nhập.
* Hệ thống phát hiện dữ liệu không khớp.

---

## US05: Phát hiện gian lận

* **As a** fraud detection system,
  **I want to** analyze the eKYC profile for fraud signals,
  **So that** the bank can reduce the risk of fake account creation.

### Acceptance Criteria

* Hệ thống kiểm tra dấu hiệu giả mạo.
* Hệ thống trả về trạng thái rủi ro.
* Hồ sơ rủi ro cao không được tự động duyệt.

---

## US06: Cấp số tài khoản tự động

* **As a** customer,
  **I want to** receive a bank account number automatically after successful eKYC,
  **So that** I can start using banking services without visiting a branch.

### Acceptance Criteria

* Hệ thống chỉ cấp tài khoản khi hồ sơ hợp lệ.
* Số tài khoản được tạo từ Core Banking.
* Khách hàng nhận được thông báo thành công trên app.

---

## US07: Theo dõi trạng thái hồ sơ

* **As a** customer,
  **I want to** see the status of my account opening process,
  **So that** I know whether my application is successful, failed, or needs retry.

### Acceptance Criteria

* Hệ thống hiển thị trạng thái xử lý.
* Trạng thái rõ ràng, dễ hiểu.
* Nếu thất bại, hệ thống hiển thị hướng dẫn phù hợp.

---

# 9. Use Cases

## UC01: Open Bank Account via eKYC

* **Use Case ID:** UC01
* **Use Case Name:** Open Bank Account via eKYC
* **Primary Actor:** Customer
* **Goal:** Mở tài khoản ngân hàng trực tuyến mà không cần ra quầy.

### Preconditions

* Khách hàng đã cài app ABC Bank.
* Khách hàng có CCCD hợp lệ.
* Thiết bị có camera và kết nối internet.

### Main Flow

1. Khách hàng mở app ABC Bank.
2. Khách hàng chọn chức năng mở tài khoản.
3. Khách hàng nhập thông tin cá nhân.
4. Khách hàng chụp ảnh mặt trước và mặt sau CCCD.
5. Hệ thống kiểm tra chất lượng ảnh.
6. Hệ thống OCR thông tin từ CCCD.
7. Khách hàng thực hiện liveness check.
8. Hệ thống so khớp khuôn mặt với ảnh CCCD.
9. Hệ thống kiểm tra gian lận.
10. Hệ thống gửi yêu cầu tạo tài khoản sang Core Banking.
11. Core Banking tạo số tài khoản.
12. App thông báo mở tài khoản thành công.

### Alternative Flow

* Nếu ảnh CCCD không đạt chất lượng, hệ thống yêu cầu chụp lại.
* Nếu liveness check thất bại, hệ thống yêu cầu thử lại.
* Nếu thông tin không khớp, hệ thống từ chối hoặc yêu cầu cập nhật.
* Nếu phát hiện gian lận, hồ sơ bị từ chối hoặc chuyển kiểm tra thủ công.

### Postconditions

* Tài khoản được tạo nếu hồ sơ hợp lệ.
* Hồ sơ được lưu trạng thái nếu thất bại hoặc cần kiểm tra thêm.

---

## UC02: Capture CCCD Images

* **Use Case ID:** UC02
* **Use Case Name:** Capture CCCD Images
* **Primary Actor:** Customer
* **Goal:** Cung cấp ảnh giấy tờ tùy thân để xác minh danh tính.

### Preconditions

* Khách hàng đã bắt đầu quy trình eKYC.
* App được cấp quyền truy cập camera.

### Main Flow

1. App hướng dẫn khách hàng chụp mặt trước CCCD.
2. Khách hàng chụp mặt trước CCCD.
3. App hướng dẫn khách hàng chụp mặt sau CCCD.
4. Khách hàng chụp mặt sau CCCD.
5. Hệ thống kiểm tra chất lượng ảnh.
6. Ảnh hợp lệ được gửi đi xử lý OCR.

### Alternative Flow

* Nếu ảnh mờ, hệ thống yêu cầu chụp lại.
* Nếu ảnh bị lóa, hệ thống yêu cầu chụp lại.
* Nếu thiếu mặt trước hoặc mặt sau, hệ thống không cho tiếp tục.

### Postconditions

* Ảnh CCCD hợp lệ được lưu để xử lý eKYC.

---

## UC03: Perform Liveness Check

* **Use Case ID:** UC03
* **Use Case Name:** Perform Liveness Check
* **Primary Actor:** Customer
* **Goal:** Xác minh khách hàng là người thật.

### Preconditions

* Khách hàng đã chụp CCCD.
* Thiết bị có camera trước hoạt động.

### Main Flow

1. App hướng dẫn khách hàng quét khuôn mặt.
2. Khách hàng thực hiện thao tác theo hướng dẫn.
3. Hệ thống kiểm tra liveness.
4. Hệ thống trả về kết quả thành công.
5. Quy trình tiếp tục sang bước face matching.

### Alternative Flow

* Nếu không nhận diện được khuôn mặt, hệ thống yêu cầu thử lại.
* Nếu phát hiện ảnh hoặc video giả mạo, hệ thống từ chối.
* Nếu kết nối lỗi, hệ thống cho phép thực hiện lại.

### Postconditions

* Kết quả liveness được lưu trong hồ sơ eKYC.

---

## UC04: Auto Create Bank Account

* **Use Case ID:** UC04
* **Use Case Name:** Auto Create Bank Account
* **Primary Actor:** eKYC System
* **Goal:** Tự động tạo tài khoản ngân hàng nếu hồ sơ hợp lệ.

### Preconditions

* Thông tin khách hàng hợp lệ.
* CCCD hợp lệ.
* Liveness check thành công.
* Face matching đạt ngưỡng.
* Fraud check không phát hiện rủi ro cao.

### Main Flow

1. eKYC System tổng hợp kết quả xác minh.
2. Hệ thống xác nhận hồ sơ đủ điều kiện.
3. Hệ thống gửi yêu cầu tạo tài khoản sang Core Banking.
4. Core Banking tạo số tài khoản mới.
5. Hệ thống nhận số tài khoản.
6. App thông báo thành công cho khách hàng.

### Alternative Flow

* Nếu Core Banking lỗi, hệ thống ghi nhận trạng thái pending.
* Nếu hồ sơ không đạt điều kiện, hệ thống không tạo tài khoản.
* Nếu phát hiện rủi ro cao, hồ sơ chuyển sang trạng thái cần kiểm tra thêm.

### Postconditions

* Tài khoản được tạo thành công hoặc hồ sơ được lưu với trạng thái phù hợp.

---

# 10. Kết luận

Tài liệu đã phân tích bài toán mở tài khoản ngân hàng trực tuyến bằng eKYC cho ABC Bank theo góc nhìn Business Analyst.

Nội dung đã bao gồm:

* Actors.
* Business Flow.
* Functional Requirements.
* Non-Functional Requirements.
* Assumptions.
* Business Rules.
* User Stories.
* Use Cases.

Quy trình được thiết kế hướng đến mục tiêu **Zero manual operation**, giúp ABC Bank tự động hóa tối đa việc mở tài khoản và giảm sự phụ thuộc vào giao dịch viên.
