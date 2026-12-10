# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** MediTriage AI trong 90 ngày tại 3 phòng khám đa khoa (Mức 0→1, khóa lỗ tối đa 93,4 triệu đồng), với gói thương mại dự kiến **5.000.000 đồng/tháng** (gồm 1.000 lượt) cộng **4.800 đồng/lượt vượt**, vì kịch bản cơ sở đạt NPV +2,13 tỷ đồng và LTV ÷ CAC 9,2 lần nhưng kịch bản xấu hết tiền ở tháng 9 (NPV −3,43 tỷ đồng).

- **Sản phẩm & 1 việc:** Trợ lý AI kiểm tra triệu chứng và phân luồng tiền khám ngoại trú cho phòng khám đa khoa; 1 việc = 1 lượt hỏi đáp triệu chứng (6–8 lượt), chạy lớp luật cờ đỏ và xuất phiếu phân luồng kèm lịch khám chuyên khoa.
- **Điều kiện mở rộng sang Mức 2 (giải ngân 500 triệu đồng):** Đạt cổng an toàn Lab 23 (0 ca bỏ sót cờ đỏ cấp cứu trên ≥ 500 lượt, tỷ lệ điều dưỡng sửa < 15%) và ≥ 2/3 phòng khám thí điểm ký cam kết gói giá (doanh thu bình quân thực thu ≥ 5,43 triệu đồng/phòng khám/tháng).
- **Bảo vệ giá qua ba phép thử:** Phí vượt 4.800 đ/lượt ≥ giá sàn 4.252 đ; biên gộp sau chia 15% đối tác HIS đạt 57,6% (ổn > 50%); tỷ lệ tiền AI ÷ doanh thu giữ dưới 30% ở cả khách thường (25,5%) và khách dùng nhiều gói kết hợp (29,1%), tránh bẫy gói không giới hạn (90,7%, âm biên sau chia). Phòng khám lớn trả 74,1% lương điều dưỡng (21 triệu/tháng) — vượt mốc 70% nhưng giữ nguyên vì 3.200 lượt tốn 160 giờ công gần trọn 1 nhân sự.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.417 đồng (gọi AI 247 đ · người kiểm tra 720 đ · hạ tầng/đánh giá/tuân thủ 450 đ · phần chìm 473,1%) | Sheet 1, B24 |
| Biên lợi nhuận gộp | 67,8% (sau chia 15% cho đối tác HIS; biên trước chia 72,6%) | Sheet 4, C7 |
| LTV ÷ CAC | 9,2 lần (LTV 110,1 triệu đ trên lợi nhuận gộp ÷ CAC 12,0 triệu đ) | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,3 lần (LTV 42,0 triệu đ ÷ CAC 18,0 triệu đ) | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 2,7 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 6,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | 2.131,7 triệu đồng (hoàn vốn dự án tháng 18; tiền mặt thấp nhất +641,8 triệu đ) | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.433,1 triệu đồng (chưa hoàn vốn 24 tháng; tiền mặt thấp nhất -1.845,4 triệu đ) | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 9 (cần kế hoạch cắt giảm sớm nếu tháng 4 ký mới < 5 phòng khám/tháng) | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (Sheet 5, B66): Doanh thu bình quân giảm.** Chỉ giảm 20% (từ 6,49 xuống 5,20 triệu đ/khách/tháng) làm NPV 24 tháng giảm **2.609,5 triệu đồng**, rơi từ +2.131,7 triệu xuống **−477,7 triệu đồng**.
- **Rủi ro phụ thuộc khách lớn (Sheet 2 B21 & Sheet 5 dòng 68):** 25% phòng khám lớn tạo **50,9% doanh thu**; nếu nhóm này bỏ đi và thay bằng phòng khám vừa, NPV lao xuống **−739,4 triệu đồng**. Biến này dễ xảy ra vì hóa đơn phòng khám lớn bằng 74,1% lương điều dưỡng (dễ mặc cả) hoặc giảm lượt dùng nếu hệ thống cảnh báo vượt mức (đối chuẩn Lab 22: 51,0% vượt chuẩn NICE).
- **Kế hoạch cắt giảm khi xấu (hết tiền tháng 9):** Nếu vào giai đoạn thương mại mà đến tháng 4 tốc độ ký mới < 5 phòng khám/tháng, hoãn tuyển mới, thu hẹp đội còn 3 người (giảm chi phí cố định từ 150 xuống 90 triệu đ/tháng) và cắt quảng cáo trực tiếp (chỉ bán qua kênh HIS chia doanh thu).
- **Luật xử lý (Sheet 7, câu 4):** **NẾU** doanh thu bình quân thực thu dưới 5,43 triệu đ/khách/tháng hoặc ký mới dưới 5 phòng khám/tháng, **TRONG** 2 tháng liên tiếp trên ≥ 10 phòng khám trả phí, **THÌ** tạm dừng tuyển dụng và quảng cáo, giảm chi phí cố định xuống 90 triệu/tháng và tách lại gói giá theo quy mô phòng khám. **KHÔNG THÌ** không hạ phí vượt hạn mức xuống dưới giá sàn 4.252 đ/lượt hay tung gói không giới hạn để kéo khách.
- **Mức cảnh báo tự tính theo dõi hằng tuần/tháng (đưa vào bảng rà soát 30/60/90 Lab 23, `ngay-23/4-ra-soat.md`):** Doanh thu bình quân < **5,43 triệu đ** · Biên gộp < **51,5%** · CAC > **20,19 triệu đ** · Khách mới tháng đầu < **5 phòng khám** (4,4 làm tròn lên) · Chi phí cố định > **253,4 triệu đ/tháng** · Tỷ lệ chia HIS > **28,9%**. Người phụ trách: Trưởng nhóm sản phẩm (hằng tuần) và Phụ trách tài chính (rà soát tháng).

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
