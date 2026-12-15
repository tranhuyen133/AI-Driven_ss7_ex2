# Duyệt Plan & Lập Plan Mới: Tìm phòng trống (Ex06)

## 1. Bảng đối chiếu hành vi trong spec với task trong plan

| Điều trong spec (`ex06/docs/specs/room-search.md`) | Task làm việc đó (`ex06/docs/plans/room-search.md`) | Cách kiểm hiện tại | Vấn đề |
|---|---|---|---|
| **Hành vi 1:** Ở màn Phòng họp có 4 ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống". | Task 1: Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Task quá lớn (gộp cả server và UI), không chỉ rõ file (`src/Rooms.jsx`). `chạy build` chỉ kiểm tra biên dịch, không kiểm tra có đủ 4 ô và nút bấm. |
| **Hành vi 2 & Tiêu chí 1, 2, 3:** Kết quả chỉ gồm phòng đủ sức chứa và không có lịch chưa hủy trùng giờ. | Task 1: Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không tách riêng phần API lọc ở server và phần hiển thị ở UI. `chạy build` không kiểm tra được logic lọc sức chứa, trùng giờ hay bỏ qua lịch đã hủy. |
| **Hành vi 3:** Không phòng nào đạt thì hiện "Không còn phòng phù hợp". | Task 1: Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không có kết quả mong đợi và cách kiểm cho trạng thái rỗng. |
| **Hành vi 4:** Bấm "Đặt phòng này" ở kết quả thì form có sẵn phòng, ngày, giờ đã tìm. | Task 1: Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không chỉ rõ file (`src/Rooms.jsx`, `src/BookingForm.jsx`) và không kiểm tra việc truyền dữ liệu sang form. |
| **Tiêu chí 4:** Giờ kết thúc không sau giờ bắt đầu thì báo lỗi. | *(Không nêu rõ, ẩn trong Task 1)* | `chạy build` | Thiếu task/bước kiểm tra validation đầu vào. |
| *(Ngoài spec)* | Task 2: Thêm bộ lọc theo tầng và thiết bị | `chạy build` | **Thừa phạm vi:** Spec không yêu cầu lọc theo tầng hay thiết bị. |
| *(Ngoài spec)* | Task 3: Làm đẹp giao diện | `xem thấy ổn` | **Thừa phạm vi & mơ hồ:** Spec không yêu cầu; "xem thấy ổn" không đo lường được. |

## 2. Trả lời bốn câu duyệt plan (Lesson 04)

1. **Mỗi hành vi trong spec đã có task làm chưa?**
   Chưa rõ ràng. Mọi hành vi và validation đều bị dồn vào một task duy nhất là Task 1 ("Làm toàn bộ phần máy chủ và giao diện"), không bóc tách từng hành vi nên rất khó theo dõi và kiểm thử.
2. **Có task nào làm điều spec không yêu cầu không?**
   Có. Task 2 (lọc theo tầng và thiết bị) và Task 3 (làm đẹp giao diện) đều không có trong spec.
3. **Mỗi task đã đủ nhỏ, chỉ rõ file sẽ sửa và kết quả mong đợi chưa?**
   Chưa. Task 1 ghi chung chung `server, src` và "có chức năng tìm phòng"; Task 3 ghi "đẹp hơn" rất mơ hồ.
4. **Cách kiểm của mỗi task có làm được và chứng minh đúng hành vi không?**
   Không. `chạy build` chỉ chứng minh code không lỗi cú pháp/đóng gói, không chứng minh được API lọc đúng hay UI hiển thị đúng. `xem thấy ổn` là cảm tính, không kiểm chứng được.

## 3. Plan mới lập lại trên `starter-booking-app`

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| **1. Tạo API tìm phòng trống và kiểm tra giờ hợp lệ** | `starter-booking-app/server/index.js` | Có endpoint `GET /api/rooms/available?date=...&start=...&end=...&people=...` trả về các phòng đủ `capacity >= people` và không trùng lịch chưa hủy; trả lỗi `400` nếu `end <= start`. | Gọi `curl` với 4 bộ dữ liệu theo tiêu chí nghiệm thu (xem mục 4 bên dưới) và kiểm tra JSON trả về. |
| **2. Thêm form tìm kiếm (4 ô + nút) và hiển thị kết quả / thông báo rỗng** | `starter-booking-app/src/Rooms.jsx` | Màn Phòng họp có 4 ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống"; hiện danh sách phòng đạt, hiện "Không còn phòng phù hợp" khi rỗng, hiện lỗi khi giờ kết thúc không sau giờ bắt đầu. | Mở app trên trình duyệt, nhập lần lượt các case: (1) 14/12, 09:00-10:00, 4 người -> không thấy Phòng Sen; (2) 14/12, 10:00-11:00, 4 người -> thấy cả 3 phòng; (3) 8 người -> không thấy Phòng Sen; (4) 10:00-09:00 -> hiện báo lỗi; (5) số người quá lớn (vd 100) -> hiện "Không còn phòng phù hợp". |
| **3. Nối nút "Đặt phòng này" sang form đặt phòng** | `starter-booking-app/src/Rooms.jsx`, `starter-booking-app/src/BookingForm.jsx` | Bấm "Đặt phòng này" ở một phòng trong kết quả thì chuyển sang form đặt phòng với phòng, ngày, giờ bắt đầu, giờ kết thúc đã điền sẵn. | Tìm phòng ngày 14/12, 10:00-11:00, 4 người; bấm "Đặt phòng này" ở một phòng bất kỳ và kiểm tra các ô trên form đặt phòng đã có đúng tên phòng, ngày `14/12`, giờ `10:00` - `11:00`. |

## 4. Tự làm thử mục "Cách kiểm" của Task 1 (các bước và dữ liệu)

Chọn **Task 1: Tạo API tìm phòng trống và kiểm tra giờ hợp lệ**.

**Các bước thực hiện:**
1. Khởi động server của `starter-booking-app`.
2. Dùng `curl` gọi lần lượt 4 request sau và đối chiếu kết quả trả về:
   - **Case 1 (Trùng lịch Phòng Sen):**
     - Dữ liệu: `date=2026-12-14`, `start=09:00`, `end=10:00`, `people=4`
     - Kỳ vọng: HTTP `200`, danh sách trả về **không** có Phòng Sen.
   - **Case 2 (Không trùng lịch, đủ chỗ):**
     - Dữ liệu: `date=2026-12-14`, `start=10:00`, `end=11:00`, `people=4`
     - Kỳ vọng: HTTP `200`, danh sách trả về có **cả 3 phòng**.
   - **Case 3 (Không đủ sức chứa):**
     - Dữ liệu: `date=2026-12-14`, `start=10:00`, `end=11:00`, `people=8`
     - Kỳ vọng: HTTP `200`, danh sách trả về **không** có Phòng Sen.
   - **Case 4 (Giờ kết thúc không sau giờ bắt đầu):**
     - Dữ liệu: `date=2026-12-14`, `start=10:00`, `end=09:00`, `people=4` (hoặc `start=10:00`, `end=10:00`)
     - Kỳ vọng: HTTP `400`, trả về thông báo lỗi giờ kết thúc phải sau giờ bắt đầu.
