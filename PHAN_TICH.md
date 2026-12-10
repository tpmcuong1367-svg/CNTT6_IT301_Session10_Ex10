# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `check_tags` | `text`: `str` | `None` | Bẫy 1 (lồng sai): `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`. Bẫy 2 (đóng thừa): `Thẻ </u> ở vị trí 12 không có thẻ mở`; dấu `<` trong `Giá < 100k` không phải thẻ nên bị bỏ qua. Bẫy 3 (chưa đóng): `Thẻ <i> ở vị trí 8 chưa đóng` (báo thẻ mở sau cùng). Bẫy 4: `<br/>` không cần đóng, `<B>` khớp `</b>` nên trả `None`. Bẫy 5: 20.000 thẻ lồng nhau vẫn trả `None`, không đệ quy |
| `review_message` | `text`: `str` | ``Hợp lệ (<số thẻ> thẻ).` (đếm mọi thẻ, kể cả thẻ tự đóng)` | ``Từ chối: <dòng lỗi của check_tags>`` |

Thẻ đóng trong thông báo giữ nguyên như trong mô tả (vd `</B>`); thẻ mở viết bằng tên chữ thường.

## 2. Ngăn xếp lưu gì; chạy tay

Với mỗi thẻ mở, ngăn xếp lưu **cặp (vị trí, tên thẻ viết thường)**: tên để so với thẻ đóng gặp sau, vị trí để in vào thông báo (`không khớp với <i> ở vị trí 8`, `<i> ở vị trí 8 chưa đóng`). Thẻ tự đóng (`<br/>`) bị bỏ qua.

Chạy tay `<b>Giảm <i>50%</b></i>`, `find_tags` cho `(0, <b>)`, `(8, <i>)`, `(14, </b>)`, `(18, </i>)`:

| Thẻ (vị trí) | Ngăn xếp sau thẻ (đáy → đỉnh) |
|---|---|
| `<b>` (0) | `[(0, b)]` |
| `<i>` (8) | `[(0, b), (8, i)]` |
| `</b>` (14) | đỉnh là `(8, i)`, tên `i` khác `b` → **dừng**, báo: `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`; ngăn xếp giữ nguyên |
| `</i>` (18) | không xét tới vì đã dừng ở lỗi đầu tiên |

## 3. Ba kiểu sai và ba thông báo

So với kiểm tra dấu ngoặc ở Lesson 02: thẻ mở là ngoặc mở (đẩy vào ngăn xếp), thẻ đóng là ngoặc đóng (đối chiếu với đỉnh).

| Kiểu sai ở dấu ngoặc | Tương ứng ở thẻ | Thông báo |
|---|---|---|
| Ngoặc đóng khi ngăn xếp rỗng (đóng thừa) | Thẻ đóng gặp khi chưa có thẻ nào mở | `Thẻ </u> ở vị trí 12 không có thẻ mở` |
| Ngoặc đóng khác loại với ngoặc mở trên đỉnh | Thẻ đóng không cùng tên với thẻ mở trên đỉnh | `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| Hết chuỗi mà ngăn xếp còn ngoặc mở | Hết mô tả mà vẫn còn thẻ mở | `Thẻ <i> ở vị trí 8 chưa đóng` |

## 4. Thẻ chưa đóng: báo thẻ nào

Khi hết mô tả mà ngăn xếp còn nhiều thẻ, ta báo thẻ ở **đỉnh** (thẻ mở sau cùng). Thẻ mở sau cùng nằm trong cùng nhất, mọi thẻ còn lại đều bao quanh nó, nên theo thứ tự lồng nó phải được đóng **trước tiên**; chỗ thiếu thẻ đóng đầu tiên là ở đó. Đây cũng là lỗi gần chỗ người bán nhập sai nhất, và đúng với yêu cầu "dòng lỗi đầu tiên". Ví dụ `<b>Hàng <i>mới`: ngăn xếp còn `b` và `i`, báo `<i>` ở vị trí 8, người bán thêm `</i>` rồi mới đến `</b>`.

## 5. Bộ dữ liệu thử

Kết quả mong đợi được tính tay trước khi chạy (đếm vị trí từ 0); cột cuối là kết quả `review_message` chạy thật.

| Bẫy | Mô tả | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| 1 | `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| 2 | `Giá < 100k, </u>bảo hành 12 tháng` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| 3 | `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| 3 | `<b>Hàng <i>mới` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` |
| 3 | `<B>x<I>` | `Từ chối: Thẻ <i> ở vị trí 4 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 4 chưa đóng` |
| 4 | `<B>Hàng chính hãng</b>` | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| 4 | `Giảm giá<br/>Bảo hành<br/>` | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| 2, 4 | `<b>x</B></i>` | `Từ chối: Thẻ </i> ở vị trí 8 không có thẻ mở` | `Từ chối: Thẻ </i> ở vị trí 8 không có thẻ mở` |
| - | (chuỗi rỗng) | `Hợp lệ (0 thẻ).` | `Hợp lệ (0 thẻ).` |
| 5 | `<b>×20000 x </b>×20000` | `Hợp lệ (40000 thẻ).` | `Hợp lệ (40000 thẻ).` |

Với dòng 20.000 thẻ `<b>` lồng nhau, mô tả đầy đủ là `"<b>" * 20000 + "x" + "</b>" * 20000`; `review_message` chạy xong trong khoảng 42 ms.

**Một mô tả làm cách "chỉ đếm số thẻ mở và đóng từng tên" sai:** `</b>x<b>`: có 1 `<b>` và 1 `</b>` nên đếm bằng nhau, nhưng thẻ đóng đứng trước thẻ mở nên sai. Hoặc `<b><i>x</b></i>`: số thẻ từng tên bằng nhau nhưng lồng sai thứ tự (bẫy 1). Đếm không biết thứ tự, ngăn xếp biết.

## 6. Độ phức tạp, và nếu cho phép thuộc tính

Gọi n là độ dài mô tả, t là số thẻ.

| Phần | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `find_tags` (có sẵn) | O(n) cho mô tả thông thường | O(t) cho list thẻ |
| Vòng duyệt thẻ trong `check_tags` | O(t), mỗi thẻ đẩy hoặc lấy một lần, mỗi lần O(1) | O(t) cho ngăn xếp (tệ nhất mọi thẻ đều là thẻ mở chưa đóng) |
| `check_tags` tổng | O(n + t) = O(n) | O(t) |

Không đệ quy nên mô tả lồng sâu không gây tràn ngăn xếp gọi hàm (bẫy 5).

**Nếu sau này cho phép thuộc tính** (vd `<a href=...>`): phần phải đổi là `find_tags` (tách thẻ phải nhận biết khoảng trắng và thuộc tính trong thẻ) và cách lấy tên thẻ (chỉ lấy từ đầu tiên sau `<` hoặc `</`). Phần giữ nguyên là logic ngăn xếp (đẩy cặp vị trí, tên; so tên khi gặp thẻ đóng; ba thông báo lỗi) và `review_message`, vì thông báo cho thẻ mở chỉ dùng tên thẻ chứ không in thuộc tính.
