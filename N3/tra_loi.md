# Tổng hợp lời giải S05-N3

## 1. Nhóm tiêu đề chính (`h1`, `h2`)
- **Bộ chọn áp dụng:** `h1, h2` (nhóm bộ chọn)
- **Số phần tử khớp:** [Điền tổng số thẻ `<h1>` + `<h2>` trên trang]
- **Vì sao không dùng bộ chọn rộng hơn:** Khoanh đúng hai cấp tiêu đề này để kiểu chữ và sắc xanh không tràn sang các khối nội dung khác (như `<p>`, `<li>`, `<h3>`...).

## 2. Các mốc giờ lịch thi đấu
- **Bộ chọn áp dụng:** `.schedule > li` (bộ chọn con trực tiếp)
- **Số phần tử khớp:** [Điền số dòng mốc giờ gốc cấp 1 trong `.schedule`]
- **Vì sao không dùng bộ chọn rộng hơn:** Ký tự `>` chặn không cho nét đậm (`700`) cùng tông `#1b4f72` kéo xuống các mục trận đấu lồng bên trong.

## 3. Danh sách các trận đấu
- **Bộ chọn áp dụng:** `.schedule ul` (bộ chọn hậu duệ)
- **Số phần tử khớp:** [Điền số danh sách con `<ul>` chứa trận đấu trong `.schedule`]
- **Vì sao không dùng bộ chọn rộng hơn:** Neo gọn trong `.schedule` để các trận giữ nét thường (`400`) và sắc xám `#3d3d3d`, đồng thời không đụng chạm tới `<ul>` ở thanh điều hướng hay chân trang.