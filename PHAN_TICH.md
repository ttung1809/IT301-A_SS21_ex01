# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. `brute` với bộ 2

Bộ 2 là `prices = [480]`, `budget = 960`. Mã cũ chạy:

- `i = 0`.
- Vòng trong `for j in range(i, len(prices))` lấy `j = 0`.
- `prices[0] + prices[0] = 480 + 480 = 960` → trả **`(0, 0)`**.

Kết quả đúng phải là `None`, vì cần hai phần tử khác nhau `i < j`. Dòng gây lỗi là:

```python
for j in range(i, len(prices)):
```

phải là `range(i + 1, len(prices))` để vòng trong chỉ xét `j > i`. Với `[480]`, không có `j > i` nên `brute` trả `None`.

Một bản đối chiếu sai nguy hiểm hơn một hàm cần kiểm tra sai vì nó có thể:

- Báo sai một hàm đúng (ví dụ `find_hash` bị báo sai ở bộ 2, 3, 4, 5), khiến nhóm loại bỏ phương án tối ưu đúng.
- Chấp nhận một hàm sai nếu hàm đó tình cờ trả cùng kết quả sai với `brute`; làm mất khả năng phát hiện lỗi thật.

Nói cách khác, bộ đối chiếu là “thước đo”; thước đo sai thì mọi kết luận kiểm thử đều không đáng tin.

## 2. Bộ 5: hai cặp đúng

Bộ 5 (đếm từ 1) là `prices = [400, 100, 500, 200]`, `budget = 600`.

- `brute` duyệt `i = 0`; các `j` lần lượt cho tổng:
  - `j = 0`: 800
  - `j = 1`: 500
  - `j = 2`: 900
  - `j = 3`: 600 → trả `(0, 3)`.
- `find_hash`:
  - `j = 0`: giá 400, cần 200, chưa có → lưu 400.
  - `j = 1`: giá 100, cần 500, chưa có → lưu 100.
  - `j = 2`: giá 500, cần 100, đã có ở vị trí 1 → trả `(1, 2)`.

Cả `(0, 3)` và `(1, 2)` đều đúng: `400 + 200 = 600` và `100 + 500 = 600`. Dòng làm `find_hash` bị báo sai là:

```python
return result == brute(prices, budget)
```

`is_valid` đã so **bằng** hai kết quả, trong khi bài toán có nhiều đáp án đúng. Cần kiểm tra tính hợp lệ của `result` thay vì so với cặp đầu tiên của `brute`.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| Hai vị trí nằm trong phạm vi `0 <= i, j < len(prices)` | `(1, 4)` với list dài 4; `(-1, 1)` với list `[300, 300]` |
| Hai vị trí khác nhau và đúng thứ tự: `i < j` | `(3, 0)` (ngược thứ tự); `(0, 0)` (ghép một giá với chính nó) |
| Tổng đúng bằng ngân sách: `prices[i] + prices[j] == budget` | Với `[400, 100, 500, 200]`, Budget 600: cặp `(0, 1)` có tổng 500 nên sai |

Trong mã, hai điều kiện đầu được gộp thành `0 <= i < j < len(prices)`. Ngoài ra `is_valid` kiểm tra `result` phải là tuple 2 phần tử và hai phần tử phải là số nguyên (không nhận `bool`, số thực, chuỗi).

## 4. Trường hợp không có cặp

`is_valid` vẫn phải gọi `brute` khi không có cặp vì `result = None` chỉ hợp lệ **khi chắc chắn không tồn tại cặp nào**. Không kiểm tra thì một hàm luôn trả `None` (kể cả khi có cặp đúng) sẽ bị coi là đúng sai.

Trong bài làm:

```python
if brute(prices, budget) is None:
    return result is None
```

Vì vậy hàm cần kiểm tra trả `(0, 1)` cho list rỗng bị bắt ngay ở nhánh `brute(...) is None`: `result` không phải `None` nên trả `False`. Nếu `brute` tìm thấy cặp mà hàm cần kiểm tra trả `None`, nhánh tiếp theo cũng trả `False`.

## 5. `adjacent_only` sau khi sửa

Sau khi sửa `brute` và `is_valid`:

- Bộ 4: `[150, 320, 480, 250, 600, 410]`, budget 730. `adjacent_only` trả `(2, 3)` vì `480 + 250 = 730`; đây là một cặp đúng.
- Bộ 5: `[400, 100, 500, 200]`, budget 600. `adjacent_only` trả `(1, 2)` vì `100 + 500 = 600`; đây cũng là cặp đúng.
- Bộ 6: `[100, 500, 300, 400]`, budget 500. Các cặp kề nhau có tổng `600`, `800`, `700`, đều khác 500 nên trả `None`. Nhưng có cặp không kề nhau `(0, 3)` với `100 + 400 = 500`. Vì vậy bộ 6 là trường hợp duy nhất `adjacent_only` bị báo sai.

Nếu bỏ bộ 6 khỏi danh sách, bộ đối chiếu sẽ báo `adjacent_only: đạt mọi bộ`. Các bộ còn lại hoặc có cặp kề nhau đúng (bộ 3, 4, 5) hoặc không có cặp nào (bộ 1, 2), nên không bộ nào phát hiện nhược điểm “chỉ xét kề nhau”. Đây là lý do bộ dữ liệu nhỏ phải có trường hợp cặp đúng đứng xa nhau.

## 6. Hai bộ dữ liệu bổ sung

Có thể thêm hai bộ nhỏ:

1. **Bắt thứ tự ngược `(j, i)`:** `prices = [400, 200]`, `budget = 600`. Cặp đúng duy nhất là `(0, 1)`; một hàm trả `(1, 0)` sẽ bị `0 <= i < j < len` từ chối.
2. **Bắt ghép một giá với chính nó:** `prices = [250, 100]`, `budget = 500`. Nếu một hàm cho phép `i == j`, nó có thể trả `(0, 0)` vì `250 + 250 = 500`, nhưng không có hai phần tử khác nhau nào cộng lại bằng 500 (`250 + 100 = 350`), nên đáp án đúng là `None`.

## 7. Chi phí của bộ đối chiếu

- `brute` có hai vòng lặp lồng nhau, tốn `O(n²)` với một bộ `n` giá.
- `is_valid` gọi `brute` trước khi kiểm tra `result`, nên mỗi bộ tốn `O(n²)`; cộng thêm chi phí của hàm cần kiểm tra (ví dụ `find_hash` `O(n)`).
- Với `m` bộ, mỗi bộ tối đa `n` giá, `cross_check` tốn `O(m·n²)` thời gian; bộ nhớ phụ cho kết quả sai là `O(m)`.
- Bộ đối chiếu chỉ nên dùng dữ liệu nhỏ vì `brute` vét cạn là `O(n²)`; nếu chạy trên dữ liệu lớn, việc kiểm thử sẽ chậm và tốn kém. Dữ liệu nhỏ đủ để phủ các trường hợp biên và các dạng đáp án (nhiều cặp đúng, cặp xa nhau, không cặp, một phần tử...). Các bài kiểm tra hiệu năng được thực hiện riêng, không dùng bộ đối chiếu vét cạn.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai | Dòng tổng kết |
|---|---|---|
| `find_hash` | `[]` | `find_hash: đạt mọi bộ` |
| `adjacent_only` | `[6]` | `adjacent_only: sai ở bộ 6` |
| Hàm luôn trả `None` | `[3, 4, 5, 6]` | `...: sai ở bộ 3, 4, 5, 6` |

Kết quả chạy thực tế:

```text
find_hash: đạt mọi bộ
adjacent_only: sai ở bộ 6
```

Sau khi sửa, `python doi_chieu_ghep.py` in đúng hai dòng yêu cầu và `python -m pytest -q` cho kết quả **5 passed**.
