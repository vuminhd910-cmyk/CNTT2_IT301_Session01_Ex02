# Phân tích lỗi và tối ưu màn hình "Đơn mua"

## 1. Lỗi tính tổng số trang (`total_pages`)

- **Phân tích:** Với `7` đơn và `3` đơn mỗi trang, phép chia lấy nguyên `7 // 3` cho kết quả bằng `2` (bị làm tròn xuống), khiến trang cuối có `1` đơn lẻ không được tính thành một trang.
- **Công thức làm tròn lên dùng số nguyên:**

  $$\text{total\_pages} = (n\_orders + size - 1) // size$$

  *(Trường hợp $n\_orders \le 0$ hoặc $size \le 0$ thì trả về `0`).*
- **Kiểm tra:**
  - `6` đơn, `size = 3`: `(6 + 3 - 1) // 3 = 8 // 3 = 2`
  - `7` đơn, `size = 3`: `(7 + 3 - 1) // 3 = 9 // 3 = 3`
  - `0` đơn, `size = 3`: `(0 + 3 - 1) // 3 = 2 // 3 = 0`

## 2. Lỗi tính vị trí bắt đầu (`start`)
- **Phân tích:** Trang `page` được đánh số từ `1`. Với trang `1`, mã hiện tại tính `start = page * size = 1 * 3 = 3`.
- **Vị trí đơn mới nhất:** Trong `newest_first`, đơn mới nhất (`DH8007`) nằm ở chỉ số `0`. Tính `start = 3` làm bỏ qua 3 đơn mới nhất và bắt đầu từ `DH8004`.
- **Cách sửa:** Đưa chỉ số trang về gốc `0` bằng công thức `start = (page - 1) * size`.


## 3. Lỗi hiển thị dữ liệu ở trang `0`

- **Nguyên nhân:** Hàm chưa kiểm tra tính hợp lệ của `page`. Khi `page = 0`, công thức cũ tính `start = 0 * 3 = 0`, vô tình lấy đúng 3 phần tử đầu của `newest_first` (3 đơn mới nhất).
- **Điều kiện cần kiểm tra trước khi lấy đơn:** Kiểm tra `page < 1`, `size <= 0`, hoặc `page > total_pages(len(orders), size)`. Nếu thỏa mãn một trong các điều kiện này thì trả về `[]`.

## 4. Lỗi bộ nhớ phụ của `orders[::-1]`

- **Số phần tử tạo thêm:** Với khách có `50.000` đơn, lát cắt `orders[::-1]` tạo thêm một danh sách mới gồm **50.000 phần tử** mỗi lần gọi.
- **Bộ nhớ phụ hiện tại:** Độ phức tạp bộ nhớ phụ của `get_page` hiện tại là $O(n)$ (với $n$ là tổng số đơn hàng).

## 5. Viết lại `get_page` chỉ tạo list `size` phần tử

Vì `orders` lưu theo thứ tự từ cũ đến mới (độ dài $n$), đơn mới nhất nằm ở chỉ số `n - 1`:

- **Vị trí đơn mới nhất của trang `page` trong `orders`:**

  $$end = n - 1 - (page - 1) \times size$$

- **Vị trí đơn cũ nhất của trang `page` trong `orders`:**

  $$begin = \max(0, end - size + 1)$$

- **Chạy tay với trang `2` (`n = 7`, `page = 2`, `size = 3`):**
  - `end = 7 - 1 - (2 - 1) * 3 = 6 - 3 = 3` (`orders[3]` là `"DH8004"`)
  - `begin = max(0, 3 - 3 + 1) = 1` (`orders[1]` là `"DH8002"`)
  - Duyệt ngược từ chỉ số `3` về `1`: `orders[3] -> "DH8004"`, `orders[2] -> "DH8003"`, `orders[1] -> "DH8002"`.
  - Kết quả: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp Big-O của `get_page`

| Tiêu chí | Trước khi sửa | Sau khi sửa |
| :--- | :--- | :--- |
| **Thời gian (Time)** | $O(n)$ | $O(size)$ |
| **Bộ nhớ phụ (Auxiliary Space)** | $O(n)$ | $O(size)$ |

## 7. Mã nguồn đã sửa (`phan_trang.py`)

```python
def total_pages(n_orders, size):
    # Số trang cần để hiển thị n_orders đơn, mỗi trang size đơn
    if n_orders <= 0 or size <= 0:
        return 0
    return (n_orders + size - 1) // size


def get_page(orders, page, size):
    # orders xếp từ cũ đến mới. Trả về list các đơn của trang page (tính từ 1), mỗi trang size đơn,
    # đơn mới nhất đứng trước. Trang không tồn tại thì trả về list rỗng.
    n = len(orders)
    if page < 1 or size <= 0 or page > total_pages(n, size):
        return []

    end = n - 1 - (page - 1) * size
    begin = max(0, end - size + 1)

    return [orders[i] for i in range(end, begin - 1, -1)]


orders = ["DH8001", "DH8002", "DH8003", "DH8004", "DH8005", "DH8006", "DH8007"]
print("Số trang (3 đơn mỗi trang):", total_pages(len(orders), 3))
print("Trang 1:", get_page(orders, 1, 3))
print("Trang 2:", get_page(orders, 2, 3))
print("Trang 3:", get_page(orders, 3, 3))
print("Trang 0:", get_page(orders, 0, 3))
print("Trang 4:", get_page(orders, 4, 3))
print("Số trang của 6 đơn:", total_pages(6, 3), "| của 0 đơn:", total_pages(0, 3))
```