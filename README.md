# Project Documentation: Computational Physiognomy System

## Project Information
- **Project Title:** Facial Personality Prediction (FPP)
- **Architecture:** Modular Two-Stage Pipeline
- **Core Objective:** Synthesizing personality reports and behavioral tendencies via automated facial morphology analysis.

## 1. System Overview
Hệ thống kết hợp giữa nhân tướng học truyền thống và kỹ thuật học máy hiện đại để phân tích các đặc điểm hình thái khuôn mặt, từ đó suy luận ra các đặc tính tâm lý, thiên hướng nghề nghiệp và hành vi.

## 2. Technical Architecture

### Stage 1: Feature Extraction & Metadata Structuring
Giai đoạn này tập trung vào việc chuyển đổi dữ liệu hình ảnh thô thành dữ liệu cấu trúc (structured data).

- **Landmark Detection:** Sử dụng các mô hình detection để xác định tọa độ các điểm mốc trên khuôn mặt.
- **Modular Cropping:** Tự động cắt các vùng đặc điểm riêng biệt (ví dụ: mũi, mắt, miệng) để xử lý chuyên sâu.
- **Metadata Schema:** Định nghĩa bộ khung dữ liệu để mô tả hình học các bộ phận.
	- **Ví dụ (Mũi):** Bridge height (độ cao sống mũi), Tip shape (hình dáng đầu mũi), Nostril visibility (độ lộ của lỗ mũi).
- **Output:** Một file metadata chứa thông số định dạng kỹ thuật của các đặc điểm khuôn mặt.

### Stage 2: Semantic Reasoning & Inference
Sử dụng sức mạnh của các mô hình Vision-Language (VLM) để thực hiện tư duy logic trên dữ liệu đã trích xuất.

- **VLM Analysis:** Mô hình tiếp nhận metadata và hình ảnh đặc điểm để thực hiện lập luận (reasoning).
- **Self-Correction Mechanism:** Hệ thống tích hợp các bước kiểm chứng chéo và tự sửa lỗi để đảm bảo tính nhất quán giữa dữ liệu hình học và kết luận tâm lý.
- **Contextual Synthesis:** Kết hợp các đặc điểm đơn lẻ thành một hồ sơ nhân cách tổng thể.

## 3. Key Methodologies
- **Computational Physiognomy:** Áp dụng tính toán định lượng vào các lý thuyết nhân tướng học.
- **Zero-Shot/Few-Shot Reasoning:** Tận dụng tri thức sẵn có của LLM/VLM trong việc phân tích hành vi con người.
- **Modular Pipeline:** Tách biệt phần "nhìn" (Vision) và phần "hiểu" (Semantics) để tối ưu hóa độ chính xác của từng giai đoạn.

## 4. Expected Outputs
- **Personality Profiles:** Phân tích các nét tính cách chủ đạo.
- **Career Path Recommendations:** Gợi ý định hướng nghề nghiệp dựa trên thiên hướng hành vi.
- **Behavioral Tendencies:** Dự đoán phản ứng và cách xử lý tình huống của đối tượng.