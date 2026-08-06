# WORKFLOW — Quy trình làm việc IT BA 

> File này mô tả toàn bộ luồng làm việc của tôi với vai trò IT BA: **mỗi giai đoạn làm gì**, **input/output là gì**, **khi nào được đi tiếp**, và **khi nào phải quay lại vòng lặp**. Các skill hỗ trợ: `requirements-analysis`, `brd-builder`, `use-case-writer`, `user-story-ac-writer`.

---

## 1. Bản đồ tổng (7 giai đoạn + 2 vòng lặp + 2 hard gate)

```
[1] RESEARCH        Nghiên cứu khách hàng · domain · bài toán
        │            → Research note + Checklist nội dung cần khai thác
        ▼
[2] ELICIT          Interview / Họp → Meeting note
        │            → Phân tích yêu cầu: bóc tách + gap check
        │  ┌──────────────────────────────┐
        └──┤ LOOP 1: còn gap BLOCKING     │
           │ → phỏng vấn lại / hỏi lại KH │
           └──────────────────────────────┘
        ▼  Yêu cầu đã rõ (0 gap blocking)
[3] SOLUTION        Brainstorm stakeholder: khó khăn + mức độ đáp ứng
        │  ┌──────────────────────────────┐
        └──┤ LOOP 2: chưa có lời giải     │
           │ → research giải pháp / PoC   │
           └──────────────────────────────┘
        ▼  ✅ CHỐT GIẢI PHÁP SẢN PHẨM
[4] BASELINE        BRD · FRD · Tiêu chí nghiệm thu
        ▼  🔒 HARD GATE 1 — KH xác nhận/ký → baseline v1.0, sau đây mọi thay đổi đi qua CR
[5] SPECIFY         SRS · Use case · API spec · CSDL · Diagram · Wireframe
        ▼
[6] TEST            Checklist → Test case → SIT → UAT
        ▼  🔒 HARD GATE 2 — UAT pass + biên bản nghiệm thu
[7] RELEASE         Go-live · bàn giao tài liệu · đào tạo · hypercare

   CROSS-CUTTING (chạy bất cứ lúc nào):
     Meeting note · CR (change request) · Traceability matrix
     Decision log · Open question log · Risk & assumption log
```

**Quy tắc đọc mũi tên:** `A → B` = B cần output của A làm input.
**Hard gate** (sau [4] và sau [6]): **không** được đi tiếp khi chưa có xác nhận bằng văn bản của khách hàng.

---

## 2. Giai đoạn 1 — RESEARCH

> Nhận bài toán / yêu cầu ở mức overview. Mục tiêu: **tìm hiểu domain, insight thường gặp**. 

| Hoạt động | Dùng khi | Input | Output |
|-----------|----------|-------|--------|
| Research khách hàng | Mới tiếp cận KH/dự án | Tên KH, ngành, brief sơ bộ | Hồ sơ KH: quy mô, mô hình kinh doanh, cơ cấu tổ chức, hệ thống đang dùng, ai là decision maker |
| Research domain | Domain lạ hoặc nhiều đặc thù | Ngành nghiệp vụ | Quy trình chuẩn của ngành, thuật ngữ, quy định pháp lý/tuân thủ, KPI đặc thù, **pain point phổ biến** |
| Research bài toán | Đã biết bài toán ở mức overview | Mô tả bài toán | Giải pháp tương tự trên thị trường, kiến trúc tham chiếu, rủi ro thường gặp, câu hỏi mở |
| Lập checklist khai thác | Trước mọi buổi interview | 3 nội dung trên | **Checklist câu hỏi** phân nhóm, có ưu tiên (must-ask / nice-to-ask) |


---

## 3. Giai đoạn 2 — ELICIT (phỏng vấn → bóc tách → gap check → lặp)

> Đây là giai đoạn **có vòng lặp bắt buộc**. Không có chuyện phỏng vấn 1 lần là rõ. Vòng lặp chỉ dừng khi gap blocking = 0.

### 3.1 Chuỗi hoạt động

| Hoạt động | Dùng khi | Input | Output |
|-----------|----------|-------|--------|
| Interview / Workshop / Họp | Có checklist khai thác | Checklist + danh sách stakeholder | Ghi âm/ghi chú thô |
| Viết meeting note | Ngay sau buổi họp (trong 24h) | Ghi chú thô | **Meeting note**: người tham dự, nội dung, **quyết định**, **yêu cầu thu được**, **open question**, action item + người chịu trách nhiệm + deadline |
| Phân tích yêu cầu (skill `requirements-analysis`) | Có meeting note hoặc tài liệu KH gửi | Meeting note / BRD cũ / tài liệu nghiệp vụ | Danh sách yêu cầu đã **bóc tách + phân loại**: FR / NFR / Business Rule / Assumption / Out-of-scope |
| Gap check | Sau khi bóc tách | Danh sách yêu cầu | **Gap report**: từng gap có loại + mức độ + câu hỏi cần hỏi lại |
| Phỏng vấn vòng tiếp | Còn gap BLOCKING | Gap report | Meeting note vòng N+1 → quay lại bước bóc tách |

### 3.2 Phân loại gap (dùng để quyết định có lặp hay không)

| Loại gap | Dấu hiệu | Mức độ mặc định |
|----------|----------|-----------------|
| **Missing** — thiếu | Có chức năng nhưng không rõ đầu vào/đầu ra/ai dùng | BLOCKING |
| **Ambiguous** — mơ hồ | "nhanh", "dễ dùng", "linh hoạt", "tự động" mà không có con số | BLOCKING nếu là FR chính |
| **Conflict** — mâu thuẫn | Hai stakeholder nói ngược nhau, hoặc mâu thuẫn với business rule đã chốt | BLOCKING |
| **Untestable** — không kiểm thử được | Không viết nổi tiêu chí nghiệm thu cho yêu cầu đó | BLOCKING |
| **Scope-unclear** — chưa rõ trong/ngoài phạm vi | Không biết phase 1 hay phase 2 | WARNING (ghi vào Out-of-scope tạm) |
| **Deferred** — KH chưa quyết được | KH cần họp nội bộ | WARNING + có deadline trả lời |

### 3.3 Quy tắc vòng lặp

- Mỗi gap có trạng thái: `Open → Answered → Closed` (hoặc `Deferred` kèm deadline).
- **Không mở giai đoạn 3 khi còn gap BLOCKING nào ở trạng thái Open.**
- Mỗi vòng lặp phải **thu hẹp** danh sách gap. Nếu vòng N+1 sinh ra nhiều gap hơn vòng N → dấu hiệu phạm vi đang phình, escalate lên PM/sponsor thay vì tiếp tục phỏng vấn.

**Điều kiện ra:** danh sách yêu cầu **rõ ràng, phân loại, không mâu thuẫn**

---

## 4. Giai đoạn 3 — SOLUTION (brainstorm stakeholder → chốt giải pháp)

> Yêu cầu đã rõ ≠ làm được. Giai đoạn này trả lời: **làm được tới đâu, làm bằng cách nào, cái gì phải đánh đổi**.

### 4.1 Hoạt động

| Hoạt động | Ai tham gia | Input | Output |
|-----------|-------------|-------|--------|
| Brainstorm khó khăn | BA + Dev lead/Architect + QC + vận hành + business owner | Danh sách yêu cầu đã rõ | Danh sách **khó khăn/rủi ro** theo từng yêu cầu (kỹ thuật, dữ liệu, tích hợp, nguồn lực, pháp lý) |
| Đánh giá mức độ đáp ứng | BA + Dev lead | Yêu cầu + khó khăn | Bảng feasibility, mỗi yêu cầu gán 1 nhãn (bảng 4.2) |
| Research giải pháp | Khi có nhãn **Cần research** | Vấn đề cụ thể | So sánh phương án (cost / effort / risk / phụ thuộc), kết quả PoC nếu cần |
| Chốt giải pháp sản phẩm | BA + business owner + Dev lead | Option matrix | **Decision log**: phương án chọn + lý do + phương án bị loại + hệ quả |

### 4.2 Thang mức độ đáp ứng

| Nhãn | Nghĩa | Hành động tiếp |
|------|-------|----------------|
| ✅ Đáp ứng ngay | Có sẵn/làm thẳng, effort rõ | Đưa thẳng vào BRD/FRD |
| ⚠️ Đáp ứng có điều kiện | Cần thêm dữ liệu / hạ tầng / thay đổi quy trình phía KH | Ghi rõ **điều kiện** vào BRD, KH phải xác nhận điều kiện đó |
| 🔍 Cần research | Chưa biết làm thế nào / chưa biết chi phí | Vào LOOP 2 — research/PoC, có deadline |
| ❌ Không đáp ứng (phase này) | Vượt ngân sách/thời gian/năng lực | Đề xuất **workaround** + đẩy sang phase sau, ghi vào Out-of-scope |


**Điều kiện ra:** ✅ giải pháp sản phẩm được chốt, có decision log, có ước lượng effort ở mức đủ để lập kế hoạch.

---

## 5. Giai đoạn 4 — BASELINE (chốt BRD · FRD · tiêu chí nghiệm thu) 🔒

> Đây là **hard gate quan trọng nhất**. Mọi tranh chấp phạm vi về sau đều được xử bằng bộ tài liệu chốt ở đây.

| Tài liệu | Nội dung bắt buộc | Người duyệt |
|----------|-------------------|-------------|
| **BRD** | Bối cảnh & vấn đề; mục tiêu SMART; stakeholder & vai trò; **phạm vi In-scope / Out-of-scope**; quy trình nghiệp vụ AS-IS → TO-BE; lợi ích/ROI; rủi ro & giả định; ràng buộc | Business owner / sponsor |
| **FRD** | Danh mục chức năng (có mã FR); mô tả từng chức năng; **business rule**; ma trận phân quyền theo vai trò; dữ liệu đầu vào/ra; báo cáo; yêu cầu phi chức năng | Business owner + Dev lead |
| **Tiêu chí nghiệm thu (UAT criteria)** | Tiêu chí **chức năng** (map 1:1 với FR); tiêu chí **phi chức năng** (số liệu cụ thể: thời gian phản hồi, số user đồng thời, uptime); tiêu chí **bàn giao** (tài liệu, đào tạo, môi trường, dữ liệu khởi tạo) | Business owner + QC |

**Điều kiện ra:** 🔒 KH xác nhận bằng văn bản BRD + FRD + tiêu chí nghiệm thu.

---

## 6. Giai đoạn 5 — SPECIFY (tài liệu kỹ thuật hoá)

> Biến FRD (ngôn ngữ nghiệp vụ) thành tài liệu đội phát triển dùng được. Nguyên tắc: **không thêm phạm vi mới ở đây** — mọi thứ viết ra phải truy ngược được về một FR trong FRD.

### 6.1 Các tài liệu

| Tài liệu | Dùng khi | Upstream | Skill hỗ trợ |
|----------|----------|----------|--------------|
| **SRS** | Luôn luôn — kỹ thuật hoá FRD thành FR/NFR/BR + Error matrix | FRD | — |
| **Use case** | Mô tả chức năng dạng business black-box | SRS/FRD | `use-case-writer` |
| **API spec** | Feature có tích hợp hoặc frontend/backend tách rời | SRS + kiến trúc | — |
| **Thiết kế CSDL** | Luôn luôn khi có dữ liệu mới | SRS + ERD | — |
| **Wireframe / Prototype** | Feature có giao diện; hoặc KH khó hình dung bằng chữ | SRS + use case | — |

### 6.2 Chọn diagram nào

| Cần thể hiện | Diagram | Ví dụ |
|--------------|---------|---------|
| Tương tác theo **thời gian** giữa ≥ 2 actor/hệ thống | **Sequence** | Login, thanh toán, webhook, gọi API bên thứ 3 |
| **Quy trình** nhiều nhánh rẽ / xử lý song song | **Activity** | Duyệt hồ sơ, hoàn tiền, quy trình nghiệp vụ TO-BE |
| Đối tượng có ≥ 3 **trạng thái** + chuyển trạng thái | **State** | Đơn hàng, hồ sơ, tài khoản |
| **Dữ liệu**: thực thể + quan hệ | **ERD** |  |
| **Phạm vi** tổng: actor nào dùng chức năng nào | **Use case diagram** |  |

### 6.3 Truy vết (traceability) — bắt buộc

```
FR (FRD)  →  UC / US  →  AC  →  Test case  →  Kết quả UAT
```

- Mỗi FR phải map ≥ 1 use case hoặc user story. FR không map được = FR mồ côi → hoặc thừa, hoặc thiếu spec.
- Mỗi AC phải map ≥ 1 test case.
- Duy trì 1 **traceability matrix** duy nhất cho cả dự án, cập nhật mỗi khi có CR.

**Điều kiện ra:** SRS/UC/API/CSDL đã review nội bộ với Dev lead + QC; traceability matrix không còn dòng mồ côi.

---

## 7. Giai đoạn 6 — TEST (SIT → UAT) 🔒

### 7.1 Luồng

```
Checklist test (outline scenario)  →  Test case chi tiết (Step/Action/Expected/Data)
        │
        ▼
SIT (đội nội bộ test)  →  fix bug  →  regression
        │
        ▼
UAT (khách hàng test theo tiêu chí nghiệm thu đã chốt ở GĐ 4)
        │
        ▼  🔒 Biên bản UAT: PASS / PASS có điều kiện / FAIL
```

| Hoạt động | Vai trò của BA | Output |
|-----------|----------------|--------|
| Checklist test | Review scope trước khi QC viết chi tiết — rẻ hơn sửa sau | `checklist-{module}.md` |
| Test case | Review: có phủ hết AC không, có phủ luồng ngoại lệ không | Bộ test case |
| SIT | Hỗ trợ làm rõ nghiệp vụ khi dev/QC tranh luận | Bug log |
| Chuẩn bị UAT | Viết kịch bản UAT theo **ngôn ngữ khách hàng**, chuẩn bị dữ liệu mẫu, hướng dẫn KH cách test | Kịch bản UAT + data mẫu |
| Chạy UAT | Ngồi cùng KH, ghi nhận, **phân định bug vs CR ngay tại chỗ** | Biên bản UAT |

### 7.2 Phân định Bug vs Change Request

| Tình huống | Kết luận |
|------------|----------|
| Hệ thống chạy **sai** so với FRD/AC đã chốt | 🐞 **Bug** — team sửa, không tính chi phí |
| Hệ thống chạy **đúng** FRD nhưng KH muốn khác đi | 📝 **CR** — vào quy trình CR, đánh giá tác động thời gian/chi phí |
| FRD **không nói gì** về tình huống đó | ⚖️ Gap của BA — thương lượng: nếu là luồng ngoại lệ hiển nhiên thì coi như bug, nếu là chức năng mới thì CR |

> Đây là lý do tiêu chí nghiệm thu phải chốt ở giai đoạn 4. Không có baseline thì mọi thứ đều thành bug.

**Điều kiện ra:** 🔒 UAT PASS (hoặc PASS có điều kiện với danh sách tồn đọng có deadline rõ ràng), có biên bản ký.

---

## 8. Giai đoạn 7 — RELEASE (bàn giao khách hàng)

| Hoạt động | Nội dung | Output |
|-----------|----------|--------|
| Chuẩn bị go-live | Checklist go-live, kế hoạch triển khai, **rollback plan**, cửa sổ thời gian | Kế hoạch triển khai |
| Dữ liệu | Migrate dữ liệu cũ / khởi tạo danh mục / tạo tài khoản người dùng | Biên bản đối soát dữ liệu |
| Tài liệu bàn giao | Hướng dẫn sử dụng theo vai trò, tài liệu quản trị, release note | Bộ tài liệu bàn giao |
| Đào tạo | Đào tạo người dùng cuối + quản trị viên; ghi hình nếu KH nhiều chi nhánh | Biên bản đào tạo |
| Nghiệm thu & bàn giao | Biên bản nghiệm thu, danh sách tồn đọng, cam kết bảo hành | Biên bản nghiệm thu |
| Hypercare | Trực hỗ trợ 1–4 tuần đầu, theo dõi lỗi phát sinh, thu feedback thực tế | Log hỗ trợ → đầu vào cho CR / phase 2 |

**Điều kiện ra:** hệ thống chạy production ổn định hết hypercare, biên bản nghiệm thu ký, tồn đọng có chủ và deadline.

---

## 9. CROSS-CUTTING (chạy xuyên suốt mọi giai đoạn)

| Việc | Khi nào | Vì sao |
|------|---------|--------|
| **Meeting note** | Sau mọi buổi họp, trong 24h | Không ghi thì 1 tuần sau chỉ còn ký ức chọn lọc |
| **Open question log** | Liên tục | Mỗi câu hỏi có: người trả lời, deadline, trạng thái |
| **Decision log** | Mỗi lần chốt | Ghi quyết định + **lý do** + phương án bị loại |
| **Risk & assumption log** | Từ GĐ 1 | Giả định không kiểm chứng = rủi ro trá hình |
| **Traceability matrix** | Từ GĐ 4 | Chống FR mồ côi, chống sót test |
| **CR (Change Request)** | Sau baseline v1.0 | Quy trình: tiếp nhận → **phân tích tác động** (phạm vi/thời gian/chi phí/tài liệu bị ảnh hưởng) → KH duyệt → cập nhật doc (BRD/FRD/SRS/UC/test case) → cập nhật traceability → tăng version baseline |

**Quy tắc CR:** một CR chưa phân tích tác động thì chưa phải CR — mới chỉ là mong muốn. Không sửa code trước khi CR được duyệt bằng văn bản.

