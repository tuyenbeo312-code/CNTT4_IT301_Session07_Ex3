# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Không có | In ra từng đơn `<i>. <mã> \| <trạng thái> \| <tiền>` và dòng cuối `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2. Nhận đơn | Mã đơn (`str`), Số tiền (`int`) | Thêm đơn `[mã đơn, "MOI", số tiền]` vào cuối danh sách và in thông báo nhận đơn thành công | Mã đơn sai định dạng: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`; Số tiền không phải số nguyên dương: `Lỗi: Số tiền phải là số nguyên dương` |
| 3. Hủy đơn | Mã đơn (`str`) | Chuyển trạng thái tất cả đơn có mã đó đang `"MOI"` sang `"HUY"`, in `Đã hủy <k> đơn.` | Danh sách rỗng, mã đơn không tồn tại, hoặc tất cả đơn mang mã đó đều đã `"HUY"`: `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4. Dọn danh sách | Lựa chọn menu phụ (`str`: `1`, `2`, `3`) | `1` bỏ đơn hủy: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`; `2` gộp đơn trùng liền nhau: `Đã gộp <k> đơn trùng. Còn <n> đơn.`; `3` đảo thứ tự: `Đã đảo thứ tự danh sách.` | Danh sách rỗng hoặc 1 đơn: không báo lỗi (`k = 0`, đảo 1 đơn giữ nguyên); đơn trùng không liền nhau (`A, B, A`): không gộp; chọn sai menu phụ: `Lựa chọn không hợp lệ.` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | In `Đã chốt danh sách đơn. Tạm biệt!` và kết thúc chương trình | Chọn sai menu chính (ngoài `1-5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách mẫu `orders = make_orders()`.
2. Lặp hiển thị menu chính (`1` Xem, `2` Nhận, `3` Hủy, `4` Dọn, `5` Thoát) và đọc lựa chọn của người dùng:
   - `1`: In danh sách đơn (hoặc `Chưa có đơn nào.` nếu rỗng).
   - `2`: Nhập mã đơn và số tiền → kiểm tra định dạng mã `PC` + 4 chữ số và số tiền nguyên dương → thêm vào cuối danh sách; nếu sai bắt `ValueError` và in `Lỗi: <thông báo>`.
   - `3`: Nhập mã đơn → duyệt đổi mọi đơn có mã đó đang `"MOI"` sang `"HUY"`, đếm số đơn hủy `k`; nếu `k == 0` báo `ValueError`, ngược lại in `Đã hủy <k> đơn.`.
   - `4`: Hiện menu phụ (`1` Bỏ đơn hủy, `2` Gộp đơn trùng liền nhau, `3` Đảo thứ tự):
     - `1`: Gọi `compact(orders)` dồn đơn `"MOI"` lên đầu bằng 2 chỉ số `read`/`write`, rồi cắt đuôi một lần `del orders[kept:]`.
     - `2`: Duyệt một lượt với 2 chỉ số `read`/`write`, chỉ giữ phần tử có mã khác phần tử ở `write - 1`, rồi cắt đuôi `del orders[write:]`.
     - `3`: Dùng 2 chỉ số `left = 0`, `right = len(orders) - 1`, hoán đổi hai đầu rồi tiến vào giữa đến khi `left >= right`.
     - Khác `1-3`: In `Lựa chọn không hợp lệ.`.
   - `5`: In `Đã chốt danh sách đơn. Tạm biệt!` và thoát vòng lặp.
   - Khác `1-5`: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Chạy tay compact

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 1 | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 2 | 2 | PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| 3 | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 4 | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 5 | 4 | PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006 | 6 |
| 6 | 5 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006 | 8 |
| 7 | 6 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006 | 10 |
| 8 | 7 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004 | 12 |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Với $n$ đơn và $k$ đơn hủy, mỗi lần gọi `remove` phải dịch toàn bộ phần tử phía sau sang trái, tổng cỡ $\frac{k(2n - k)}{2}$ (với 200.000 đơn, 100.000 đơn hủy là khoảng $1{,}5 \times 10^{10}$ phép dịch) | $O(n^2)$ |
| Dồn tại chỗ | Tối đa $n$ phần tử (mỗi phần tử chỉ được duyệt qua 1 lần và ghi/hoán đổi tối đa 1 lần; với 200.000 đơn tối đa 200.000 lượt) | $O(n)$ |

`del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được vì nó cắt bỏ phần đuôi của list nên không phải dịch chuyển phần tử nào phía sau, chỉ giải phóng tham chiếu $n - k$ phần tử cuối trong thời gian $O(n - k) \le O(n)$, giữ nguyên độ phức tạp tổng thể là $O(n)$.
