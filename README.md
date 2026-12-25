# AI điều khiển máy tính

AI nhìn màn hình, tự bấm chuột, gõ chữ. Chỉ hỏi trước khi xóa hoặc cài đặt. Lịch sử lưu trong thư mục `lich_su`.

## Cài và chạy
Tải bản đúng máy ở mục **Releases**, hoặc chạy từ mã nguồn: Windows bấm `CHAY.bat`; macOS/Linux chạy `sh chay.sh`.

- macOS: cấp quyền **Accessibility** và **Screen Recording**. Bản tải về chưa ký: chuột phải → Open, hoặc cho phép trong Privacy & Security. Chạy `chmod +x` trước.
- Ubuntu/Linux: dùng phiên **Xorg** (không phải Wayland), cài `sudo apt install xclip python3-tk python3-venv`, và `chmod +x` file tải về.
- Android/iOS: **không điều khiển được điện thoại**, chỉ làm điều khiển từ xa. Trên máy tính chạy `CHAY_DIEN_THOAI.bat` (hoặc thêm `--dienthoai`), mở đường link in ra bằng điện thoại cùng Wi-Fi. Giao một việc trên máy tính trước.

## Máy tính bảng Android 11 trở lên qua Wi-Fi (không cần cài app)
1. Tải **SDK Platform-Tools** từ developer.android.com, đặt thư mục `platform-tools` cạnh phần mềm.
2. Trên máy tính bảng bật Tùy chọn nhà phát triển, bật **Gỡ lỗi không dây** (Wireless debugging).
3. Chọn **Ghép nối thiết bị bằng mã ghép nối**, nhập IP:cổng và mã vào trang web. Ô IP:cổng kết nối lấy ở màn hình Gỡ lỗi không dây.
4. Hai máy cùng Wi-Fi. Xong việc thì tắt Gỡ lỗi không dây.

## Cảnh báo
- Việc nhận ra thao tác xóa/cài dựa vào model và từ khóa, có thể sót. Đừng để AI chạy khi không trông.
- Ảnh toàn màn hình được gửi tới hãng model.
- Chế độ điện thoại dùng HTTP không mã hóa: chỉ bật ở Wi-Fi nhà, không chia sẻ đường link.
- Dừng khẩn cấp: đẩy chuột vào góc màn hình.
