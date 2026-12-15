# Bài tập 1: Sửa lỗi mất kết nối Grafana - Prometheus

## 1. Bước 1: Đọc log lỗi và xác định nguyên nhân

Khi toàn bộ Dashboard Grafana hiển thị lỗi **`No data`**, tiến hành kiểm tra log của container `grafana`:

```bash
docker logs grafana --tail 50
# Hoặc theo dõi log theo thời gian thực:
docker logs -f grafana