# E-Learning Platform

Hệ thống nền tảng học trực tuyến hoàn chỉnh với giao diện người dùng, giao diện quản trị và API backend.

## 📋 Tổng quan

Dự án E-Learning Platform là một hệ thống học trực tuyến toàn diện, bao gồm 3 module chính:

- **elearning-client**: Giao diện người dùng cho học viên
- **elearning-admin**: Giao diện quản trị cho giảng viên và quản trị viên
- **elearning-api**: API backend xử lý logic và dữ liệu

## 🏗️ Kiến trúc hệ thống

```
┌─────────────────┐      ┌─────────────────┐
│ elearning-client│      │ elearning-admin │
│   (React + TS)  │      │   (React + TS)  │
│   Tailwind CSS  │      │     Ant Design  │
└────────┬────────┘      └────────┬────────┘
         │                        │
         └────────┬───────────────┘
                  │
         ┌────────▼────────┐
         │ elearning-api   │
         │  (NestJS + TS)  │
         │     Prisma      │
         └─────────────────┘
```

## 🚀 Công nghệ sử dụng

### Frontend (Client)
- **React 19** - Thư viện UI
- **TypeScript** - Ngôn ngữ lập trình
- **Vite** - Build tool
- **Tailwind CSS** - Framework CSS

### Frontend (Admin)
- **React 19** - Thư viện UI
- **TypeScript** - Ngôn ngữ lập trình
- **Vite** - Build tool
- **Ant Design** - UI Component Library

### Backend (API)
- **NestJS 11** - Framework Node.js
- **TypeScript** - Ngôn ngữ lập trình
- **Prisma** - ORM Database
- **Jest** - Testing framework

## 📦 Cài đặt

### Yêu cầu hệ thống
- Node.js >= 18.x
- npm hoặc yarn
- Database (PostgreSQL/MySQL/SQLite)

### Cài đặt dependencies

```bash
# Cài đặt dependencies cho tất cả các module
cd elearning-api && npm install
cd ../elearning-admin && npm install
cd ../elearning-client && npm install
```

## 🔧 Chạy ứng dụng

### Development Mode

**Backend API:**
```bash
cd elearning-api
npm run start:dev
```

**Admin Dashboard:**
```bash
cd elearning-admin
npm run dev
```

**Client Application:**
```bash
cd elearning-client
npm run dev
```

### Production Mode

**Backend API:**
```bash
cd elearning-api
npm run build
npm run start:prod
```

**Frontend (Admin & Client):**
```bash
# Build Admin
cd elearning-admin
npm run build

# Build Client
cd elearning-client
npm run build
```

## 🧪 Testing

```bash
# API Unit Tests
cd elearning-api
npm run test

# API E2E Tests
cd elearning-api
npm run test:e2e

# Test Coverage
cd elearning-api
npm run test:cov
```

## 📁 Cấu trúc thư mục

```
freelance/
├── elearning-api/          # Backend API
│   ├── src/                # Source code
│   ├── prisma/             # Database schema
│   └── test/               # Test files
├── elearning-admin/        # Admin dashboard
│   ├── src/                # Source code
│   └── public/             # Static assets
└── elearning-client/       # Client application
    ├── src/                # Source code
    └── public/             # Static assets
```

## 🌟 Tính năng chính

### Cho học viên (Client)
- Xem danh sách khóa học
- Đăng ký và học các khóa học
- Theo dõi tiến độ học tập
- Tham gia bài kiểm tra và làm bài tập

### Cho quản trị viên (Admin)
- Quản lý khóa học
- Quản lý người dùng
- Quản lý nội dung bài giảng
- Thống kê và báo cáo
- Quản lý thanh toán

### Backend API
- Authentication & Authorization
- RESTful API endpoints
- Database management với Prisma
- Error handling & validation

## 📝 Scripts chính

### elearning-api
- `npm run start:dev` - Chạy server ở development mode
- `npm run build` - Build production
- `npm run test` - Chạy unit tests
- `npm run lint` - Kiểm tra code style

### elearning-admin & elearning-client
- `npm run dev` - Chạy development server
- `npm run build` - Build production
- `npm run preview` - Preview production build
- `npm run lint` - Kiểm tra code style

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Vui lòng tạo pull request hoặc issue để thảo luận về các thay đổi bạn muốn thực hiện.

## 📄 License

Dự án này được phát triển cho mục đích học tập và nghiên cứu.

## 👨‍💻 Tác giả

Phát triển bởi thangnv

---

*Cập nhật lần cuối: Tháng 1, 2026*
