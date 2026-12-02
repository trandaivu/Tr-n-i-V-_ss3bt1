# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem đơn | Danh sách đơn hiện tại | In từng đơn có số thứ tự và dòng tổng COD | Danh sách rỗng in `Danh sách đơn đang trống.` |
| 2. Thêm | Mã, tên, quận và COD nhập dưới dạng chuỗi | Thêm đơn với mã viết hoa, COD là số nguyên và in số đơn mới | Mã trống hoặc trùng, tên hoặc quận trống, COD không phải số nguyên không âm đều in `Lỗi: …` và giữ nguyên danh sách. |
| 3. Tra cứu | Mã đơn (`str`) | In đơn tìm được và số lần so sánh | Bỏ khoảng trắng hai đầu, đổi mã sang chữ hoa. Mã không có thì báo không tìm thấy sau khi so sánh hết danh sách. |
| 4. Đếm theo quận | Tên quận (`str`) | In số đơn, kể cả 0 | Bỏ khoảng trắng hai đầu và so khớp bỏ qua hoa thường. Tên trống in `Lỗi: Quận không được để trống`. |
| 5. Thoát | Lựa chọn `5` | In `Đã lưu ca làm việc. Tạm biệt!` và dừng | Các lựa chọn ngoài 1–5, như `abc`, `7`, `2.5` hoặc rỗng, in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Lấy bản sao dữ liệu mẫu bằng `make_orders()`.
2. In menu, đọc lựa chọn và gọi chức năng tương ứng. Tầng menu nhận dữ liệu và in kết quả, tầng nghiệp vụ xử lý danh sách.
3. Sau mỗi thao tác hoặc lỗi nhập, quay lại menu. Chọn 5 thì in lời chào và kết thúc.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | `GH1001` → 1 | 1, tốt nhất nếu `n > 0` |
| Mã ở cuối | `GH1005` → 5 | `n`, xấu nhất |
| Mã không có | `GH9999` → 5 | `n`, xấu nhất |

Danh sách rỗng có 0 lần so sánh.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem đơn và tổng COD | `O(n)` | Duyệt danh sách để in và tính tổng. |
| 2. Thêm đơn | `O(n)` xấu nhất | Dò mã trùng trước khi thêm cuối danh sách. |
| 3. Tra cứu | `O(1)` tốt nhất, `O(n)` xấu nhất | Tìm tuần tự rồi dừng khi gặp mã. |
| 4. Đếm theo quận | `O(n)` | Xét quận của từng đơn. |
