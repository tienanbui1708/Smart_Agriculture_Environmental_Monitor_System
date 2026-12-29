# SSH vào Raspberry Pi qua Tailscale

Dùng để xem log, kiểm tra service và quản trị mini-server. App, dashboard và
`run_server.ps1 -Action Check/Watch` dùng HTTPS nên **không cần** SSH.

Cài đặt các phần khác sau khi clone: [SETUP.md](../SETUP.md).

| Mục | Giá trị |
|---|---|
| User | `admin` |
| Địa chỉ Tailscale | `100.104.200.110` (hoặc `admin.tailb1f0ba.ts.net`) |
| Địa chỉ LAN | `192.168.1.5` khi kiểm tra ngày 2026-12-29; có thể thay đổi |
| Xác thực | SSH key hoặc mật khẩu user `admin` (OpenSSH, cổng 22) |

Đã kiểm tra ngày 2026-12-29: đăng nhập bằng key từ laptop phát triển thành công. Các
bước cho máy mới bên dưới chưa được chạy thử trọn vẹn trên một máy khác.

## Máy đã được cấp quyền

Bật Tailscale rồi chạy:

```powershell
ssh admin@100.104.200.110
```

Phải có `admin@`. Nếu bỏ đi, SSH dùng tên user Windows và Pi sẽ từ chối.

## Thiết lập máy mới

Máy mới cần **đường mạng tới Pi** và **quyền đăng nhập**.

### 1. Kết nối Tailscale

Cài [Tailscale](https://tailscale.com/download), đăng nhập bằng **tài khoản của chính
mình**. Chủ tailnet chia sẻ máy Pi cho tài khoản đó (Tailscale admin → Machines → Pi →
Share) hoặc mời vào tailnet. Không dùng chung tài khoản của chủ tailnet; các máy của cùng
một người thì dùng chung tài khoản của người đó.

Kiểm tra trên Windows (Linux/macOS chỉ cần `tailscale status`):

```powershell
tailscale status
Test-NetConnection 100.104.200.110 -Port 22
```

`TcpTestSucceeded` phải là `True`. Nếu Pi không có trong danh sách, nhờ chủ tailnet cấp
quyền. Máy cùng LAN với Pi có thể bỏ qua bước này và dùng IP LAN.

### 2. Tạo SSH key trên máy mới

Nếu đã có `id_ed25519` thì bỏ qua lệnh đầu, **không ghi đè key cũ**. Thay `ten-may` bằng
tên dễ nhận biết để sau này thu hồi đúng key.

```powershell
ssh-keygen -t ed25519 -C "ten-may"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

Trên macOS/Linux, lệnh thứ hai là `cat ~/.ssh/id_ed25519.pub`.

### 3. Thêm public key vào Pi

Thành viên mới gửi dòng `.pub` cho chủ repo để thêm giúp. Người thêm key chạy lệnh sau trên
một máy đã SSH được, thay nội dung trong dấu nháy đơn bằng nguyên dòng `.pub`:

```powershell
ssh admin@100.104.200.110 "echo 'ssh-ed25519 AAAA... ten-may' >> ~/.ssh/authorized_keys"
```

Phải dùng `>>`; dùng `>` sẽ xóa key của các máy khác. Nếu biết mật khẩu user `admin`, có
thể chạy lệnh này ngay trên máy mới.

### 4. Đăng nhập lần đầu

```powershell
ssh admin@100.104.200.110
```

SSH sẽ hỏi có tin máy chủ không. Chỉ gõ `yes` khi fingerprint ED25519 trùng với:

```text
SHA256:9XLi7mi9AH1BOzzx4qxIT1CFsc3sbqdpHkZxZUexx3o
```

## Lệnh kiểm tra thường dùng

Chạy trên Pi, chỉ đọc:

```bash
systemctl is-active saems-mqtt saems-ingestor saems-legacy-ingestor saems-api
journalctl -u saems-ingestor -n 30 --no-pager
journalctl -u saems-api -f
```

Hoặc chạy từ thư mục gốc repo trên Windows:

```powershell
.\scripts\windows\run_server.ps1 -Action Services
.\scripts\windows\run_server.ps1 -Action Logs
.\scripts\windows\run_server.ps1 -Action Logs -PiHost 192.168.1.5   # đi qua LAN
```

Trên Linux ([scripts/linux/README.md](../scripts/linux/README.md)):

```bash
scripts/linux/run_server.sh services
scripts/linux/run_server.sh logs
```

## Thu hồi quyền của một máy

Đăng nhập vào Pi, mở `nano ~/.ssh/authorized_keys`, xóa đúng dòng có tên máy đó rồi lưu.
Giữ phiên SSH đang mở và thử đăng nhập ở terminal khác trước khi thoát. Nếu người đó biết
mật khẩu `admin` thì phải đổi cả mật khẩu; nếu cần, gỡ thiết bị khỏi tailnet.

## Lỗi thường gặp

| Thông báo | Cách xử lý |
|---|---|
| `Permission denied (publickey,password)` | Kiểm tra có `admin@`; kiểm tra key đã được thêm vào Pi |
| `Connection timed out` | Bật Tailscale, chạy `tailscale status`, kiểm tra Pi còn online |
| `Could not resolve hostname` | Kiểm tra chính tả hoặc dùng IP `100.104.200.110` |
| `tailnet policy does not permit you to SSH to this node` | Chủ tailnet cần cấp quyền trong policy |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Dừng lại, xác nhận với người quản lý Pi trước khi xóa key cũ trong `known_hosts` |

## Bảo mật

- Chỉ chia sẻ file `.pub`. Không gửi hoặc commit private key `id_ed25519`.
- Mỗi máy dùng một key riêng để thu hồi độc lập.
- Không ghi mật khẩu, API token hoặc nội dung `.env` vào repo.
