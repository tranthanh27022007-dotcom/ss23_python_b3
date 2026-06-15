## 1. Cấu trúc thư mục dự án

aviation_system/
main.py
core/
**init**.py
logistics.py
manager.py
utils/

**init**.py
time_helper.py
file_helper.py
aviation_logs/

## 2. Tại sao không nên dùng from math import \*

Lệnh:
from math import \*
sẽ import toàn bộ hàm và biến từ thư viện math vào namespace hiện tại.
Nhược điểm:

- Gây ô nhiễm namespace.
- Dễ xảy ra xung đột tên biến.
- Khó xác định hàm đến từ thư viện nào.
- Khó bảo trì khi dự án lớn.
