# Handoff: Tính năng Đổi phòng (giữ nguyên giờ)

## 1. Bối cảnh & Mục tiêu
- **Bối cảnh**: Phòng Mai sắp sửa máy chiếu, nhiều người cần chuyển các lịch đã đặt sang phòng khác mà **giữ nguyên ngày và khung giờ**.
- **Hiện trạng ban đầu**: `starter-booking-app` mới chỉ hỗ trợ `Đổi giờ` (`PATCH /api/bookings/:id/reschedule`) và `Hủy lịch` (`PATCH /api/bookings/:id/cancel`), chưa có chức năng `Đổi phòng`.
- **Phân chia 2 phiên**:
  - **Hội thoại 1 (đã xong)**: Đề xuất và dựng giao diện đổi phòng trên frontend, **chưa lưu** xuống backend/DB.
  - **Hội thoại 2 (tiếp theo)**: Đọc bản bàn giao này, triển khai API backend + nối frontend để lưu thật, sau đó kiểm thử đầy đủ **trường hợp thành công** và **trường hợp trùng phòng đích**, kèm bằng chứng dữ liệu trong SQLite.

---

## 2. Quy tắc nghiệp vụ (Bắt buộc)
1. **Đổi phòng không sửa dòng cũ**:
   - Không `UPDATE room_id` trực tiếp trên dòng lịch hiện tại.
   - Phải **đánh dấu hủy dòng cũ** (gán `cancelled_at = new Date().toISOString()` với điều kiện `cancelled_at IS NULL`) và **tạo một dòng lịch mới** (`INSERT INTO bookings ...`) với `room_id` mới, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time` (`cancelled_at` là `NULL`).
   - Hai thao tác hủy cũ + tạo mới phải nằm trong cùng một SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`), giống cách làm hiện tại của endpoint `/api/bookings/:id/reschedule` trong `server/index.js`.
2. **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên**:
   - Trước khi hủy dòng cũ, kiểm tra xem ở phòng đích (`room_id = newRoomId`) trong cùng ngày (`date = existing.date`) có lịch nào đang hoạt động (`cancelled_at IS NULL`) bị trùng khung giờ (`start_time < existing.end_time AND end_time > existing.start_time`) hay không.
   - Nếu có trùng: trả về lỗi HTTP `409` (ví dụ `{ error: 'Phòng đã có người đặt trong giờ này' }`) và **không thay đổi gì trong DB** (lịch cũ giữ nguyên `cancelled_at = NULL`, không tạo dòng mới).
3. **Kiểm tra hợp lệ bổ sung**:
   - Lịch gốc `id` phải tồn tại và chưa bị hủy (`cancelled_at IS NULL`), nếu không trả `404`.
   - `roomId` đích phải hợp lệ, tồn tại trong bảng `rooms`, và khác `existing.room_id` (nếu không hợp lệ hoặc trùng phòng hiện tại trả `400`; phòng không tồn tại trả `404` hoặc `400`).

---

## 3. Đã xong (Hội thoại 1)

### Thiết kế & Giao diện đã dựng (chưa lưu)
- **`src/MyBookings.jsx`**:
  - Tải danh sách phòng từ `GET /api/rooms` vào state `rooms` (kèm `roomsError` nếu tải lỗi).
  - Thêm nút **`Đổi phòng`** (`btn-secondary`) vào `.booking-actions` của từng `.booking-card`, đặt cạnh `Đổi giờ` và `Hủy lịch`.
  - Quản lý trạng thái độc lập giữa các chế độ trên từng thẻ (`changingRoomId`, `selectedNewRoomId`, `roomChangeError`, `roomChangeNotice`): mở form `Đổi phòng` sẽ tự đóng form `Đổi giờ` và xác nhận `Hủy lịch` (và ngược lại).
  - Dựng form đổi phòng inline (`.booking-edit-form`) gồm:
    - Dòng tóm tắt read-only (`.booking-room-summary`): hiển thị phòng hiện tại và khung giờ được giữ nguyên (`Đang ở <roomName> · Giữ nguyên giờ: <date> (<startTime>–<endTime>)`).
    - Dropdown `<select>` chọn phòng mới: liệt kê các phòng khác với phòng hiện tại (`availableRooms = rooms.filter(room => room.id !== booking.roomId)`), hiển thị rõ tên phòng và sức chứa (`<name> (<capacity> người)`), option mặc định `-- Chọn phòng mới --`.
    - Validation client-side: báo lỗi inline `.booking-edit-error` nếu chưa chọn phòng hoặc chọn trùng phòng hiện tại.
    - Nút **`Lưu phòng`** (`btn-primary`) và **`Đóng`** (`btn-secondary`).
  - Hàm `saveRoomChange(event, booking)` hiện là placeholder xem trước có `TODO (Hội thoại 2)`: hiển thị thông báo `.booking-edit-notice` cho biết chưa lưu, **không gọi API** và **không thay đổi state `bookings` hay DB**.
- **`src/styles.css`**:
  - Thêm `flex-wrap: wrap` cho `.booking-actions`.
  - Thêm style `.booking-room-summary` và `.booking-edit-notice`.
- **Backend chưa chỉnh sửa**: `server/index.js` và `server/db.js` giữ nguyên hoàn toàn.

### Đã thử gì ở Hội thoại 1
1. **Cài đặt và build**:
   - Chạy `npm install` thành công.
   - Chạy `npm run build` (Vite 7.1.5): build sạch không lỗi (`dist/index.html`, CSS 3.50 kB, JS 196.65 kB).
2. **Khởi chạy server & kiểm tra API / proxy**:
   - Chạy `npm run server` (`http://localhost:5191`) và `npm run dev` (`http://localhost:5190`): cả hai khởi động không lỗi.
   - Gọi `GET http://localhost:5191/api/rooms`: trả về 3 phòng (`Phòng Sen` 6 người, `Phòng Trúc` 10 người, `Phòng Mai` 20 người).
   - Gọi `GET http://localhost:5191/api/bookings?owner=Nam`: trả về 2 lịch của Nam (`id=1` Phòng Sen `2026-12-14 09:00–10:00`, `id=2` Phòng Mai `2026-12-15 14:00–15:30`).
   - Gọi `GET http://localhost:5190/` (HTTP 200) và `GET http://localhost:5190/api/rooms` qua Vite proxy (trả đủ 3 phòng).
3. **Kiểm tra dữ liệu SQLite giữ nguyên chưa bị lưu**:
   - Chạy `npm run show:bookings`: xác nhận bảng `bookings` chỉ có đúng 3 dòng seed ban đầu (`id=1, 2, 3`), tất cả đều `cancelled_at: null`.
4. **Ghi chú về kiểm thử trình duyệt**:
   - Đã thử mở trình duyệt bằng Chrome DevTools nhưng không kết nối được vì máy hiện chưa bật Chrome remote debugging (`DevToolsActivePort` không tồn tại). Hội thoại 2 cần kiểm tra kỹ hành vi trực tiếp sau khi nối API.

---

## 4. Chưa làm — Việc cần thực hiện ở Hội thoại 2

### 4.1. Triển khai API backend (`server/index.js`)
- Thêm endpoint đề xuất: `PATCH /api/bookings/:id/change-room`
  - **Request JSON**: `{ "roomId": 2 }` (ép kiểu / kiểm tra số nguyên dương).
  - **Luồng xử lý**:
    1. Parse JSON; kiểm tra `roomId` hợp lệ (`Number.isInteger(targetRoomId) && targetRoomId > 0`). Nếu sai → `400` `{ error: 'Thông tin chưa hợp lệ' }`.
    2. Tìm lịch gốc: `SELECT id, room_id, owner, title, date, start_time, end_time FROM bookings WHERE id = ? AND cancelled_at IS NULL`. Không có → `404` `{ error: 'Không tìm thấy' }`.
    3. Kiểm tra `targetRoomId === existing.room_id` → `400` `{ error: 'Phòng mới phải khác phòng hiện tại' }`.
    4. Kiểm tra phòng đích tồn tại trong bảng `rooms` (`SELECT id FROM rooms WHERE id = ?`). Không có → `404` `{ error: 'Không tìm thấy phòng' }`.
    5. Kiểm tra trùng phòng đích:
       ```sql
       SELECT id FROM bookings
       WHERE room_id = ? AND date = ? AND cancelled_at IS NULL
         AND start_time < ? AND end_time > ?
       ```
       Tham số: `(targetRoomId, existing.date, existing.end_time, existing.start_time)`.
       Nếu có kết quả → trả `409` `{ error: 'Phòng đã có người đặt trong giờ này' }` (lịch cũ giữ nguyên).
    6. Trong transaction (`BEGIN` ... `COMMIT` / `ROLLBACK`):
       - `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` (kiểm tra `updated.changes === 0` thì `ROLLBACK` và trả `404`).
       - `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)` với `(targetRoomId, existing.owner, existing.title, existing.date, existing.start_time, existing.end_time)`.
    7. Lấy lại lịch mới bằng `BOOKING_SELECT WHERE b.id = ?` và trả `200` `{ ok: true, booking }`.

### 4.2. Kết nối Frontend (`src/MyBookings.jsx`)
- Thay thế placeholder trong `saveRoomChange(event, booking)` bằng lời gọi `fetch(`/api/bookings/${booking.id}/change-room`, { method: 'PATCH', headers: {'content-type': 'application/json'}, body: JSON.stringify({roomId: Number(selectedNewRoomId)}) })`.
- Thêm state `savingRoomId` để disable nút `Lưu phòng` và `Đóng` trong lúc gọi API (tương tự `savingId` ở `Đổi giờ`).
- Khi thành công (`response.ok`):
  - Cập nhật `bookings`: thay item `item.id === booking.id` bằng `result.booking` (sắp xếp lại theo `date`, `startTime` giống `saveTimeChange`).
  - Đóng form đổi phòng (`setChangingRoomId(null)`, reset `selectedNewRoomId` và `roomChangeError`).
- Khi lỗi (vd `409`): hiển thị `result.error` vào `roomChangeError`, giữ nguyên danh sách lịch hiện tại.
- Dọn state `roomChangeNotice` (và class `.booking-edit-notice` nếu không còn dùng).

### 4.3. Kiểm thử bắt buộc ở Hội thoại 2 (kèm dữ liệu)
Chạy API + kiểm tra dữ liệu bằng `npm run show:bookings` (và kiểm tra build `npm run build` + kiểm thử UI nếu trình duyệt khả dụng):

1. **Trường hợp thành công**:
   - Dữ liệu ban đầu có lịch `id=2`: Nam, `Demo cho khách`, `Phòng Mai` (`room_id=3`), `2026-12-15`, `14:00–15:30`.
   - Đổi lịch `id=2` sang `Phòng Trúc` (`room_id=2`).
   - **Kiểm chứng**:
     - Response `200` trả về `booking` mới (`id=4`, `roomId=2`, `roomName: 'Phòng Trúc'`, giữ nguyên `date: '2026-12-15'`, `startTime: '14:00'`, `endTime: '15:30'`).
     - Kết quả `npm run show:bookings`: dòng `id=2` có `cancelled_at` khác `null` (không bị sửa `room_id`), và xuất hiện dòng mới `id=4` với `room_id=2`, `cancelled_at = null`.
     - `GET /api/bookings?owner=Nam` chỉ còn hiển thị lịch mới (`id=4`), không còn hiển thị lịch đã hủy (`id=2`).

2. **Trường hợp trùng phòng đích**:
   - Tạo điều kiện trùng ở phòng đích: ví dụ dùng `POST /api/bookings` tạo lịch cho người khác (vd `Lan`) đặt `Phòng Sen` (`room_id=1`) ngày `2026-12-15` khung `14:30–15:00` (giao với `14:00–15:30`).
   - Thử đổi lịch đang hoạt động của Nam (`id=4`, `2026-12-15 14:00–15:30`) sang `Phòng Sen` (`room_id=1`).
   - **Kiểm chứng**:
     - Response `409` với thông báo lỗi (`Phòng đã có người đặt trong giờ này`).
     - Kết quả `npm run show:bookings`: dòng lịch hiện tại của Nam (`id=4`) vẫn nguyên vẹn (`cancelled_at = null`, `room_id=2`), không có dòng mới nào được thêm.

---

## 5. Lệnh hữu ích & Ghi chú kỹ thuật
- `npm run server`: chạy API server tại `http://localhost:5191` (dùng `node:sqlite`, DB lưu tại `server/data.db`).
- `npm run dev`: chạy Vite dev server tại `http://localhost:5190` (proxy `/api` sang `5191`).
- `npm run show:bookings`: in bảng `bookings` hiện tại trong `server/data.db` (gồm cả cột `cancelled_at`).
- `npm run build`: kiểm tra build production frontend.
- Dữ liệu seed mặc định (tạo tự động trong `server/db.js` nếu bảng `rooms` rỗng):
  - Rooms: `1: Phòng Sen (6)`, `2: Phòng Trúc (10)`, `3: Phòng Mai (20)`.
  - Bookings:
    - `id=1`: `room_id=1`, `Nam`, `Họp nhóm tuần`, `2026-12-14`, `09:00–10:00`
    - `id=2`: `room_id=3`, `Nam`, `Demo cho khách`, `2026-12-15`, `14:00–15:30`
    - `id=3`: `room_id=2`, `Hà`, `Phỏng vấn`, `2026-12-14`, `13:30–14:30`
