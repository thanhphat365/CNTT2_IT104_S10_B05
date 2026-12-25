# Phiếu kết quả kiểm – Bài 05

**Họ tên:** Nguyễn Thành Phát  
**Lớp:** CNTT2  
**Trình duyệt:** Google Chrome (chưa ghi phiên bản)

| Nội dung kiểm tra | Kết quả |
|---|---|
| `python kiem_tra.py 5` | Đạt 81/81 mục. |
| W3C HTML – `index.html` | 0 lỗi, 0 cảnh báo. |
| W3C CSS – `css/style.css` | 0 lỗi. |
| Bố cục ở 390 px | Mỗi dòng có 1 thẻ sản phẩm. Chân trang có 4 cột, chia thành 2 dòng, mỗi dòng 2 cột. Trang không cần cuộn ngang. |
| Chiều rộng một cột chân trang | Mỗi cột rộng 159 px. Sau khi trừ phần đệm hai bên và khoảng cách giữa hai cột, em tính được `(390 - 2 × 24 - 24) / 2 = 159` px. |

## Độ ưu tiên của bộ chọn

**a) Đưa `.footer-col h2` lên đầu tệp**

Tiêu đề vẫn có màu trắng (`#ffffff`). Bộ chọn `.footer-col h2` có thêm một lớp nên có độ ưu tiên cao hơn `h2`, dù được viết trước.

**b) Đổi bộ chọn ở đầu tệp thành `h2`**

Tiêu đề chuyển sang màu xanh (`#1f5f8b`). Lúc này cả hai quy tắc đều dùng `h2` nên có cùng độ ưu tiên. Trình duyệt áp dụng màu xanh vì khai báo này nằm sau khai báo màu trắng.
