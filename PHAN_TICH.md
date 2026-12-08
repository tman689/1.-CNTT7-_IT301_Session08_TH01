# Phân tích và thiết kế: hàng chờ Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu | lựa chọn (str) | thực hiện chức năng 1-6 | Sai lựa chọn: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |
| 1. Xem hàng chờ | không | chuỗi `to_text()` và `Đang chờ: <n> khách` | Hàng trống: `None`, `Đang chờ: 0 khách` |
| 2. Lấy số | không | `Đã cấp số <số>. Phía trước có <k> khách.` | Sau khi gọi hết hoặc khách cuối bỏ về: số mới vẫn nối đúng vào hàng |
| 3. Gọi khách | không | `Mời khách số <số> đến quầy.` | Hàng trống: `Không còn khách trong hàng chờ.` |
| 4. Tra vị trí | số thứ tự (str) | `<số> đang ở vị trí <p>, còn <p-1> khách phía trước.` | Sai dạng: `Lỗi: Số thứ tự phải có dạng VP và 3 chữ số`. Không có: `Lỗi: Không có số <số> trong hàng chờ` |
| 5. Khách bỏ về | số thứ tự (str) | `Khách số <số> đã rời hàng chờ.` | Giống chức năng 4 |
| 6. Thoát | không | `Bưu cục đóng cửa. Hẹn gặp lại!` | không |

Chữ thường (`vp003`) và khoảng trắng đầu/cuối được chấp nhận.

## 2. Luồng chương trình

```
line = make_line()
lặp:
    in menu, đọc lựa chọn
    1: in to_text(), count()
    2: số = take_ticket(line); in số, count() - 1
    3: thử call_next(line); nếu IndexError thì báo hết khách
    4: đọc số; position(line, số); in vị trí
    5: đọc số; leave(line, số); in thông báo
    6: chào, thoát vòng lặp
    khác: báo lựa chọn không hợp lệ
    nếu ValueError: in "Lỗi: <thông báo>"
```

## 3. Sơ đồ head, tail sau từng thao tác

```
Ban đầu (make_line)
head -> [VP001] -> [VP002] -> [VP003] -> [VP004] -> None      tail = VP004

Gọi khách (VP001)
head -> [VP002] -> [VP003] -> [VP004] -> None                 tail = VP004

Lấy số (VP005)
head -> [VP002] -> [VP003] -> [VP004] -> [VP005] -> None      tail = VP005

Tra vị trí vp003 (hàng không đổi): vị trí 2

Tra VP3 (sai dạng, hàng không đổi)

Khách cuối VP005 bỏ về
head -> [VP002] -> [VP003] -> [VP004] -> None                 tail lùi về VP004

Lấy số (VP006)
head -> [VP002] -> [VP003] -> [VP004] -> [VP006] -> None      tail = VP006

Gọi hết khách
head = None, tail = None

Lấy số (VP007)
head -> [VP007] -> None                                       tail = VP007
```

## 4. Trường hợp biên

| Phương thức | Trường hợp | Trước | Sau / kết quả |
|---|---|---|---|
| remove_first | rỗng | `None` | `IndexError`, hàng không đổi |
| remove_first | một node | `A` | trả `A`; head = tail = None |
| remove_first | trúng head | `A -> B` | trả `A`; còn `B` |
| remove_first | trúng tail (chỉ khi có một node) | `B` | trả `B`; head = tail = None |
| remove_first | không có | không áp dụng | hàm không tìm theo giá trị |
| remove | rỗng | `None` | `False` |
| remove(A) | một node | `A` | `True`; head = tail = None |
| remove(A) | trúng head | `A -> B -> C` | `True`; `B -> C` |
| remove(C) | trúng tail | `A -> B -> C` | `True`; `A -> B`, tail = B |
| remove(X) | không có | `A -> B` | `False`; không đổi |

## 5. Big-O

| Phương thức | Big-O | Lý do |
|---|---|---|
| add_last | O(1) | có sẵn tail, không phải duyệt |
| remove_first | O(1) | chỉ dời head, không dời cả hàng như `pop(0)` (O(n)) |
| count | O(n) | duyệt toàn bộ |
| find | O(n) | xấu nhất duyệt đến cuối |
| remove | O(n) | phải tìm node và node đứng trước |
| to_text | O(n) | duyệt toàn bộ rồi ghép chuỗi |