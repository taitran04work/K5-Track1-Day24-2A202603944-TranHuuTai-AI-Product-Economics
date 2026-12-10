# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ trong 3 tháng với 30 văn phòng, giá 1.990.000 đồng/tháng gồm 1.000 hoá đơn và 2.200 đồng cho mỗi hoá đơn vượt, vì kịch bản cơ sở còn NPV 935,5 triệu đồng và LTV ÷ CAC 10,1 lần nhưng kịch bản xấu hết tiền tháng 7.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Biến nguy hiểm nhất là doanh thu bình quân mỗi khách. Khi giảm 20%, NPV cơ sở giảm 2.900,6 triệu đồng còn -1.965,1 triệu đồng và hết tiền tháng 8; văn phòng lớn 4.000 hoá đơn đang trả 107,4% lương nên khách có thể rời. Biến này dễ thay đổi theo tỷ lệ dùng và quyết định thanh toán.

NẾU doanh thu bình quân dưới 3.713.926 đồng TRONG 2 tháng liên tiếp trên ít nhất 20 văn phòng, THÌ dừng mở rộng, hoãn tuyển và cắt chi phí bán hàng. KHÔNG THÌ không hạ phí cố định hoặc phí vượt xuống dưới giá sàn 2.113 đồng/hoá đơn. Người phụ trách theo dõi hằng tuần: chuyên viên kinh doanh tổng hợp doanh thu 20 văn phòng và tỷ lệ khách dùng nhiều; người đầu mối quyết định là lãnh đạo sản phẩm.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
