# Day 17 Submission

**Student:** Nguyễn Tiến Thành - 2A202600487
**Date:** 25/04/2026
**Product idea:** Một tiện ích mở rộng (Browser Extension) "Semantic Video Workspace", cho phép sinh viên truy vấn ngữ nghĩa và trích xuất ghi chú có gắn timestamp trực tiếp từ video bài giảng đang phát trên trình duyệt.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**

> Việc "click vào timestamp do AI tạo ra để nhảy đến đoạn video tương ứng" mang lại giá trị tiết kiệm thời gian đủ lớn để sinh viên chấp nhận cài đặt một tiện ích mở rộng và cấp quyền truy cập tab trình duyệt.

**In-Scope** (tối đa 3):

- **[Chat & Timestamp Jump]** — _Test giả định: Trích xuất ngữ nghĩa nhanh hơn tìm thủ công._ (Bắt buộc không thể cắt vì đây là Core Value. Mọi câu trả lời của AI phải đi kèm nút bấm nhảy đến giây cụ thể trong video).
- **[Auto-Context Note-taking]** — _Test giả định: Tránh chuyển đổi context làm đứt luồng tư duy._ (Bắt buộc giữ để tạo thói quen/Lock-in user: Bấm 1 nút đưa cả video frame + transcript + câu trả lời của AI vào side-panel).

**Out-of-Scope:**

- **[Tính năng Upload/Hosting Video]** — Lý do bỏ: Unit economics sẽ âm (tốn tiền lưu trữ/compute) và rủi ro pháp lý cao. MVP giải quyết bằng cách chạy dưới dạng Extension đọc trực tiếp từ trình phát Canvas/LMS/YouTube.
- **[Tính năng Collaborative Sharing]** — Lý do bỏ: Cần chứng minh được giá trị cá nhân (Personal Utility) trước khi cố gắng tạo hiệu ứng mạng lưới (Network Effect). Càng làm nhiều càng loãng MVP.

**Non-Goals:**

- **Ranh giới đỏ 1:** Không xây dựng một Video Player hay LMS mới, chỉ "kí sinh" (overlay) lên player có sẵn của nhà trường.
- **Ranh giới đỏ 2:** Không tóm tắt toàn bộ nội dung video (TL;DR). Chỉ giải quyết bài toán Q&A tra cứu điểm kiến thức vi mô (Micro-learning).

---

## 2. PRD Skeleton

### Problem Statement

> Khi cần tra cứu lại một điểm kiến thức cụ thể, sinh viên STEM và Y khoa phải chịu sự đứt gãy luồng tư duy và mất trung bình 15-30 phút chỉ để tua (scrubbing) timeline video tìm kiếm một khoảnh khắc kéo dài vài chục giây.

### Target User

> Sinh viên các khối ngành nặng về học thuật (STEM, Y khoa) đang trong giai đoạn chạy nước rút (làm đồ án, ôn thi cuối kỳ) - nối tiếp chính xác từ Customer Segment Card Day 16.

### User Stories

**Story 1:**

> As a sinh viên đang gấp rút ôn thi, I want gõ một câu hỏi về "cơ chế backpropagation", so that AI chỉ thẳng cho tôi phút thứ 45:12 - nơi thầy giáo giải thích và vẽ sơ đồ trên bảng, giúp tôi hiểu bài ngay lập tức.
> **Story 2:**
> As a người học bận rộn, I want ấn nút "Capture" khi đang xem một đoạn khó hiểu, so that hệ thống tự động lưu hình ảnh slide, transcript và tóm tắt của AI vào chung một khối ghi chú ở góc phải màn hình.

### AI-Specific

**Model Selection:**

- **Model:** Whisper API (chuyển đổi audio sang text) kết hợp Claude-3-Haiku (hoặc Gemini 1.5 Flash) cho tác vụ RAG Q&A.
- **Lý do chọn:** Tiêu chí sống còn của MVP là Tốc độ và Chi phí. Claude-3-Haiku/Gemini Flash có tốc độ inference cực nhanh và chi phí token rẻ, tối ưu tốt cho luồng text dài như transcript video bài giảng.
- **Trade-offs chấp nhận:** Chấp nhận văn phong trả lời của AI đôi khi hơi khô khan hoặc thiếu diễn đạt mượt mà, miễn là tốc độ phản hồi dưới 3 giây.
- **Trade-offs không chấp nhận:** TUYỆT ĐỐI KHÔNG chấp nhận AI "bịa" ra Timestamp (Hallucinated Timestamp). Nếu đưa ra mốc thời gian, mốc đó phải có thực.

**Data Requirements:**

- **Nguồn:** Audio stream và DOM text trích xuất on-the-fly từ tab trình duyệt của user.
- **Owner:** Dữ liệu xử lý in-memory (tạm thời) trong phiên làm việc, không lưu trữ vĩnh viễn trên server để lách rủi ro bản quyền nhà trường.
- **Update frequency:** Real-time theo tiến trình phát video của user.

**Fallback UX:**

- **Chiến lược:** _Graceful Handover_ (Chuyển giao mượt mà cho con người) kết hợp _Expectation Management_.
- **Trigger:** Khi thuật toán Vector Search trả về độ tương đồng (similarity) < 0.65, hoặc AI báo confidence thấp (không tìm thấy khái niệm user hỏi).
- **Hệ thống làm gì cụ thể:** Thay vì báo lỗi ngớ ngẩn "Tôi không biết", UI hiển thị: _"AI không tìm thấy định nghĩa chính xác, nhưng thuật ngữ này được nhắc đến nhiều nhất ở khu vực này."_ Đồng thời, trên thanh timeline của video player sẽ xuất hiện một **dải màu vàng mờ (Heatmap)** đánh dấu vùng thời gian (ví dụ 12:00 - 15:00) chứa các từ khóa liên quan.
- **User Options:** User click vào dải màu vàng để tự rà soát bằng sức người, cảm giác vẫn được hỗ trợ thu hẹp phạm vi thay vì bị AI bỏ rơi.

### Success Metrics

- **Primary metric:** Timestamp Click-Through Rate (CTR) - Tỷ lệ user thực sự click vào mốc thời gian AI gợi ý để tua video.
- **Ngưỡng thành công:** > 40% số câu hỏi sinh ra lượt click vào timestamp.
- **Timeframe đo lường:** 2 tuần kể từ ngày user cài extension (rơi vào cao điểm mùa thi).

### Dependencies & Constraints

- Trình duyệt (Chrome/Edge) có thể block tiện ích mở rộng truy cập vào shadow DOM của một số hệ thống LMS có bảo mật cao (như Canvas/Blackboard). Cần test kỹ khả năng chèn script (inject script).

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng Chat & Timestamp Jump)

> "Chúng tôi tin rằng **việc cung cấp timestamp chính xác đến từng giây kèm câu trả lời AI** sẽ giúp **sinh viên ôn thi** đạt được **trạng thái hiểu bài mà không cần tua video thủ công**."
> Chúng tôi sẽ biết mình đúng khi thấy **Timestamp CTR đạt mức > 40%** trong **2 tuần đầu mùa thi**.

- **Riskiest assumption:** AI sẽ bị ảo giác (hallucinate) và trỏ sai timestamp quá nhiều lần trong các phiên đầu, khiến user mất niềm tin và gỡ cài đặt.
- **Cách test cheapest:** Dựng một landing page giả lập (Wizard of Oz) hoặc bản Prototype Extension chỉ chạy được trên 5 video YouTube học thuật đã được đánh index thủ công cực kỳ chuẩn xác, mời 20 user nội bộ dùng thử và đo tỷ lệ click.

---

## 4. PMF Scorecard

**Aha Moment:**

> **Hành vi cụ thể:** Khi user đặt câu hỏi -> AI trả về đáp án -> User click vào nút timestamp [12:45] -> Video Player _ngay lập tức_ nhảy đến đúng giây giảng viên đang nói câu đó. (Khoảnh khắc nhận ra mình vừa tiết kiệm được 30 phút rà soát mù quáng).

**Actionable Metric:**

> **Weekly High-Intent Users:** Tỷ lệ người dùng có ít nhất 3 lượt "Jump to Timestamp" thành công mỗi tuần.

**PMF Method:**

> **Sean Ellis Test:** Khảo sát "Bạn sẽ cảm thấy thế nào nếu không thể dùng extension này nữa?". Ngưỡng thành công: > 40% chọn "Rất thất vọng".

**Vanity Metrics tôi sẽ không dùng:**

- Số lượt tải (Downloads) từ Chrome Store (Tải về nhưng không mở lúc học thì vô nghĩa).
- Tổng số lượng Token LLM đã tiêu thụ (Hỏi nhiều không đồng nghĩa với việc tìm ra đáp án nhanh).

---

## 5. AI Critique Log

**Điểm AI chỉ ra từ Bản A:**

1. **[Issue 1 - Scope Creep]:** Bản A yêu cầu sinh viên tải video lên server. Chi phí lưu trữ cực lớn, rào cản UX cao và vi phạm bản quyền video của trường.
   - **Action:** Accept hoàn toàn.
   - **Lý do:** Pivot sang mô hình Browser Extension xử lý on-the-fly. Giải quyết triệt để rủi ro pháp lý và unit economics.
2. **[Issue 2 - Lazy Fallback]:** Bản A thiết kế Fallback UX chỉ là hiện dòng chữ "Không tìm thấy". Điều này làm gãy luồng UX.
   - **Action:** Accept hoàn toàn.
   - **Lý do:** Đưa ra khái niệm "Heatmap / Graceful Handover". Biến cái sai của AI thành một gợi ý khoanh vùng, nhường quyền quyết định cuối cùng cho user.
3. **[Issue 3 - Metric Flaw]:** Bản A dùng "Số lượng query" làm Success Metric. Đây là Vanity Metric, user hỏi nhiều có khi do AI trả lời sai nên phải hỏi lại liên tục.
   - **Action:** Accept hoàn toàn.
   - **Lý do:** Đổi sang "Timestamp CTR". Click chứng tỏ câu trả lời/mốc thời gian có giá trị thực tế.

**Thay đổi lớn nhất giữa Version A và Version B:**

> Sự chuyển mình từ tư duy "Làm một hệ thống AI" sang "Làm một sản phẩm AI giải quyết nỗi đau". Ở bản B, tính thực tế được đặt lên hàng đầu: gạch bỏ rủi ro hosting video, chấp nhận sự không hoàn hảo của Model bằng cách thiết kế Fallback UX thông minh (Heatmap) và chọn các chỉ số đo lường (CTR, High-Intent Users) phản ánh đúng giá trị cốt lõi.

---

## 6. Self-assessment

**Mắt xích nào trong [MVP Boundary -> PRD -> Hypothesis -> PMF] bạn đang yếu nhất?**

> **Hypothesis & Measurement.** Việc tracking được sự kiện "User click vào timestamp và ở lại xem video đủ lâu" trên một trình phát video (Video Player) không thuộc quyền kiểm soát của mình (LMS của trường đại học) là một thách thức cực lớn về tracking frontend. Nếu không thu thập được data này, mọi Hypothesis đều vô nghĩa.

**Open questions bạn muốn giải đáp tiếp:**

1. Có nên chuyển hướng sang bán giải pháp API (B2B) trực tiếp cho các trường học tích hợp vào hệ thống LMS của họ, thay vì đánh du kích B2C qua Browser Extension?
2. Bài toán "Cold Start": Khi user đầu tiên mở một video hoàn toàn mới, sẽ mất bao lâu để hệ thống nghe và transcribe xong audio? Làm sao để giữ chân user trong lúc hệ thống đang loading?
