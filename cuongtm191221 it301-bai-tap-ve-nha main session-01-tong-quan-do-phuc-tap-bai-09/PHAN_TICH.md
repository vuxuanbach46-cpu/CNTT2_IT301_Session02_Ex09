# Phân tích và thiết kế: khung giờ cao điểm


## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

- **Vì sao 24 ô đếm là đủ:** Chỉ cần biết tổng số đơn theo từng giờ tròn `0..23` và duyệt một lượt rồi tăng `counts[h] += 1`, không cần lưu từng đơn nên không tốn thêm bộ nhớ khi số đơn tăng.
- **Các ô khác 0 sau kịch bản chạy thử:** _(cập nhật thêm các mốc giờ khác 0 nếu danh sách mẫu của bạn có)_

| Giờ | Số đơn |
| --- | ------ |
| 9   | 1      |
| 13  | 1      |
| 20  | 3      |
| 21  | 1      |

## 3. Các bước kiểm tra trong `parse_hour`

1. `s = text.strip()` (xử lý thừa khoảng trắng hai đầu).
2. Kiểm tra `len(s) == 5` (không đạt -> trả về `None`).
3. Kiểm tra `s[2] == ":"` (không đạt -> trả về `None`).
4. Kiểm tra `s[:2].isdigit()` và `s[3:].isdigit()` (không đạt -> trả về `None`).
5. Ép `hour = int(s[:2])`, `minute = int(s[3:])`, kiểm tra `0 <= hour <= 23` và `0 <= minute <= 59`; hợp lệ trả về `hour`, sai trả về `None`.

- **Vì sao kiểm tra độ dài, dấu `:` và `.isdigit()` trước `int()`:** Tránh lỗi `ValueError` khi gặp chữ/ký tự lạ và tránh lỗi `IndexError` hoặc cắt sai chuỗi trước khi ép kiểu.

## 5. Độ phức tạp

| Hàm                 | Thời gian | Bộ nhớ phụ |
| ------------------- | --------- | ---------- |
| `parse_hour`        | $O(1)$    | $O(1)$     |
| `count_by_hour`     | $O(n)$    | $O(1)$     |
| `peak_hour_message` | $O(n)$    | $O(1)$     |

So với cách lưu tất cả các giờ rồi sắp xếp:

- **Thời gian:** 24 ô đếm chỉ duyệt 1 lần nên $O(n)$, nhanh hơn cách lưu + sắp xếp tốn $O(n \log n)$ khi có hàng trăm nghìn đơn.
- **Bộ nhớ phụ:** 24 ô đếm luôn cố định $O(1)$, tiết kiệm hơn cách lưu toàn bộ danh sách giờ tốn $O(n)$.

## 6. Thêm khung giờ vắng nhất

- **Cần thêm:** Giữ nguyên `counts` 24 ô; khi duyệt `h` từ `0` đến `23`, tìm thêm `min_hour` với điều kiện `counts[h] > 0` và `counts[h] < min_orders`.
- **Độ phức tạp:** Không đổi — thời gian vẫn $O(n)$, bộ nhớ phụ vẫn $O(1)$.
