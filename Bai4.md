# Bài 4: Phân tích & Lựa chọn Iterative Prompting

## 1. Đáp án lựa chọn

**Chọn phương án C.**

Phương án C thể hiện đúng nhất tư duy **Iterative Prompting** vì người dùng không bỏ cuộc, không bắt đầu lại từ đầu một cách mơ hồ, mà tiếp tục cải thiện phản hồi của AI dựa trên kết quả chưa đạt yêu cầu ở lượt trước.

---

## 2. Vì sao phương án C đúng?

Iterative Prompting là quá trình cải thiện kết quả AI theo từng vòng lặp. Quy trình cơ bản gồm:

**Đánh giá → Nhận diện lỗi → Tinh chỉnh prompt**

Phương án C đáp ứng đầy đủ quy trình này.

### Đánh giá

Người dùng nhận ra đoạn code AI trả về chưa tối ưu vì thuật toán đang duyệt từ `2` đến `n - 1`.

Cách làm này có độ phức tạp gần **O(n)**, chậm khi kiểm tra số lớn.

### Nhận diện lỗi

Người dùng chỉ rõ vấn đề cụ thể:

* Vòng lặp chạy đến `n - 1`.
* Thuật toán quá chậm với số lớn.
* Chưa áp dụng cách kiểm tra tối ưu bằng căn bậc hai của `n`.

Việc chỉ rõ lỗi giúp AI hiểu chính xác phần nào cần sửa, thay vì đoán lại toàn bộ yêu cầu.

### Tinh chỉnh

Người dùng đưa ra chỉ dẫn bổ sung rõ ràng:

* Sửa vòng lặp chỉ chạy đến `Math.sqrt(n)`.
* Giảm độ phức tạp thuật toán từ **O(n)** xuống **O(sqrt(n))**.

Đây là cách phản hồi hiệu quả vì nó tận dụng ngữ cảnh của phiên chat cũ và hướng AI sửa đúng điểm chưa đạt.

---

## 3. Vì sao phương án A không hiệu quả?

Phương án A là:

> Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

Phương án này không đúng với tư duy Iterative Prompting vì người dùng dừng quy trình cải thiện prompt ngay sau phản hồi đầu tiên chưa tốt.

AI có thể trả lời chưa chính xác ở lần đầu nếu prompt chưa đủ ràng buộc. Cách làm hiệu quả hơn là phản hồi lại, chỉ ra lỗi và yêu cầu AI chỉnh sửa. Vì vậy, bỏ cuộc không giúp cải thiện kết quả và cũng không tận dụng được khả năng hỗ trợ của AI.

---

## 4. Vì sao phương án B không hiệu quả?

Phương án B là:

> Mở một phiên chat mới từ đầu và dán lại prompt ban đầu nhưng đổi từ viết hoa.

Phương án này không hiệu quả vì chỉ thay đổi hình thức chữ viết, không bổ sung thông tin kỹ thuật mới. AI vẫn có thể hiểu yêu cầu giống lần trước và tiếp tục trả về thuật toán chưa tối ưu.

Ngoài ra, mở phiên chat mới còn làm mất ngữ cảnh cũ. Điều này khiến AI không biết phản hồi trước đó sai ở đâu và cần sửa điểm nào.

---

## 5. Kết luận

**Phương án C là lựa chọn đúng nhất** vì thể hiện đầy đủ quy trình Iterative Prompting:

* **Đánh giá:** Nhận ra code hiện tại chậm.
* **Nhận diện lỗi:** Chỉ rõ vòng lặp chạy đến `n - 1`.
* **Tinh chỉnh:** Yêu cầu sửa thuật toán để chỉ duyệt đến `Math.sqrt(n)`.

Vì vậy, đáp án đúng là: **Phương án C**.
