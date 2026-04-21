1. Tách cấu hình khỏi code
    Code chỉ xử lý logic
    Cấu hình để riêng → dễ quản lý

2. Dễ thay đổi mà không cần sửa code
    Chỉ cần sửa file .properties
    Không cần build lại (trong nhiều trường hợp)

3. Hỗ trợ nhiều môi trường
    application-dev.properties
    application-prod.properties

4. Code sạch hơn 
    Không còn string “cứng” trong code