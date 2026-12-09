# Phân tích và thiết kế: định dạng số tiền MoMo

## 1. Input / Output

| Hàm | Đầu vào | Trả về bình thường | Trả về / xử lý trong các bẫy |
|---|---|---|---|
| `format_money(amount)` | `amount: int` | Chuỗi số tiền có dấu chấm ngăn cách mỗi nhóm ba chữ số từ phải sang trái. | Số âm được giữ bằng dấu `-` ở đầu. Số dưới `1000` trả về chuỗi số không có dấu chấm. |
| `receipt_line(name, amount)` | `name: str`, `amount: int` | Chuỗi `Chuyển tiền cho <tên>: <số tiền>đ` với tên đã chuẩn hóa khoảng trắng. | Tên chỉ gồm khoảng trắng thì ghi `Không rõ người nhận`. |

## 2. Ba câu hỏi kiểm tra đệ quy

### `format_money(amount)`

- **Trường hợp cơ sở là gì?** Nếu `amount < 1000` sau khi xử lý dấu âm, hàm trả về `str(amount)`. Đây là phần cuối không còn ba chữ số để tách.
- **Ghép phần nhỏ hơn ra sao?** Tách `head = amount // 1000` và `tail = amount % 1000`. Định dạng `head` bằng lời gọi đệ quy rồi ghép dấu `.` cùng phần đuôi đủ ba chữ số.
- **Mỗi lần gọi tiến về cơ sở thế nào?** `head` nhỏ hơn `amount` và tiếp tục chia cho `1000` cho đến khi nhỏ hơn `1000`.

Số âm được xử lý trước khi đệ quy để phần đệ quy chỉ làm việc với số dương:

```python
if amount < 0:
    return "-" + format_money(-amount)
```

## 3. Chạy tay `format_money(1005000)`

| Lời gọi | `amount` | `head` | `tail` | Kết quả quay lên |
|---|---:|---:|---:|---|
| Gọi ngoài | `1005000` | `1005` | `000` | `"1.005.000"` |
| Gọi đệ quy | `1005` | `1` | `005` | `"1.005"` |
| Cơ sở | `1` | — | — | `"1"` |

Quá trình quay lui:

```text
format_money(1)       -> "1"
format_money(1005)    -> "1" + "." + "005" = "1.005"
format_money(1005000) -> "1.005" + "." + "000" = "1.005.000"
```

Cách viết nhanh chỉ ghép `str(remainder)` sẽ tạo `"1.5.0"`: `1005 % 1000 = 5` nhưng `"5"` thiếu hai số `0`, nên phải giữ phần đuôi đủ ba chữ số.

## 4. Độ sâu đệ quy và cách thay thế bằng chuỗi

Với số có `d` chữ số, mỗi lời gọi bỏ tối đa ba chữ số, nên cần khoảng `d / 3` lời gọi. Các số tiền thực tế không chạm ngưỡng `RecursionError`; Python thường hỗ trợ khoảng `1000` mức đệ quy, tương ứng số có khoảng `3000` chữ số trở lên.

Cách dùng `str(amount)` rồi chèn dấu chấm từ phải sang trái không cần đệ quy:

- **Ưu điểm:** Dễ duyệt từng nhóm ba chữ số và không dùng ngăn xếp lời gọi.
- **Nhược điểm:** Phải tự xử lý dấu âm và ghép chuỗi ở vị trí đúng.

Hai cách đều có thể cho kết quả đúng khi giữ đủ ba chữ số ở nhóm sau nhóm đầu và đặt dấu `-` riêng ở đầu số.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi tính tay | Kết quả chạy thật |
|---:|---|---|
| `0` | `"0"` | `"0"` |
| `950` | `"950"` | `"950"` |
| `1005` | `"1.005"` | `"1.005"` |
| `1000005` | `"1.000.005"` | `"1.000.005"` |
| `1234567` | `"1.234.567"` | `"1.234.567"` |
| `2500000000` | `"2.500.000.000"` | `"2.500.000.000"` |
| `-999` | `"-999"` | `"-999"` |
| `-1500000` | `"-1.500.000"` | `"-1.500.000"` |
| `""` với `20000` trong `receipt_line` | `Chuyển tiền cho Không rõ người nhận: 20.000đ` | `Chuyển tiền cho Không rõ người nhận: 20.000đ` |

## 6. Độ phức tạp

Theo số chữ số `d`, hàm có khoảng `O(d)` lời gọi và ghép chuỗi ở mỗi mức, nên thời gian tổng thể xấp xỉ `O(d²)`; bộ nhớ ngăn xếp là `O(d)`.

Theo giá trị `n`, số chữ số `d = O(log n)`, nên thời gian tổng thể xấp xỉ `O((log n)²)`. Cách đệ quy bằng chia `1000` và cách duyệt chuỗi từ phải sang trái đều cho cùng kết quả nếu xử lý đủ ba chữ số cho mỗi nhóm.
