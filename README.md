# 🏨 Hotel & Property Management System (PMS)

A complete **Hotel and Property Management System** that combines a **Flutter mobile application** for hotel customers and a **React web dashboard** for hotel staff, supported by a **Node.js / Express REST API** and a **MySQL database**.

The system automates hotel reservations, room management, employee scheduling, salary tracking, maintenance issue reporting, and budget monitoring through a unified platform. It is designed for small and medium-sized hotels and property managers in Algeria.

---

## 📱 Features

### 👤 Customer (Mobile Application — Flutter)

- 🔐 **Authentication** — Email and password registration/login, email verification code, and password reset.
- 🛏️ **Room Browsing** — Browse rooms by category (Standard, Luxury, Family, etc.), view top-rated rooms and customer reviews.
- 📄 **Room Details** — View photos, descriptions, capacity, nightly prices, and availability status.
- 📅 **Reservations** — Book rooms by selecting check-in and check-out dates and view personal reservations.
- 👤 **Profile Management** — View and update personal information and profile picture.
- ⚠️ **Report an Issue** — Submit problems directly to hotel management.
- 🔔 **Notifications** — Receive reservation updates and system messages.

### 🛠️ Administrator (Web Dashboard)

- 📊 **Dashboard** — View total rooms, available rooms, ongoing reservations, occupancy rate, and monthly revenue.
- 👥 **User Management** — Create, update, delete accounts, and manage user roles.
- 🏠 **Room Management** — Add, update, and delete rooms (name, number, type, capacity, price, status, image, and description).
- 🧰 **Issue Management** — View and manage problems reported by users.

### 💼 Property Manager (Web Dashboard)

- 🧑‍🤝‍🧑 **Employee Management** — Add, update, and remove employees and configure their salaries.
- 🗓️ **Staff Scheduling** — Weekly, monthly, and daily calendar with role-based filtering.
- 💰 **Budget Overview** — Monitor total expenses, salaries, revenue, and profit.

### 🛎️ Receptionist (Web Dashboard)

- ➕ **New Reservation** — Select rooms and dates with automatic total price calculation.
- 📋 **Reservation Management** — View, update, cancel, and confirm reservations, including bookings made through the mobile application.
- 🕒 **Staff Schedule** — View employee schedules.

---

## 👥 User Roles and Responsibilities

| Role | Platform | Main Responsibilities |
|---|---|---|
| **Customer** | Mobile (Flutter) | Browse rooms, make and cancel reservations, manage profile, report issues |
| **Administrator** | Web (React) | Manage users, roles, rooms, statistics, and reported issues |
| **Property Manager** | Web (React) | Manage employees, salaries, schedules, maintenance, and budget |
| **Receptionist** | Web (React) | Manage reservations, check-ins/check-outs, and staff schedules |

---

## 🏗️ System Architecture

The project follows a **client-server architecture** based on a RESTful API.

```text
┌──────────────────┐     ┌──────────────────┐
│  Mobile Flutter  │     │   Web Application│
│     (Client)     │     │      (React)     │
│                  │     │ (Admin/Manager/  │
│                  │     │  Receptionist)   │
└────────┬─────────┘     └────────┬─────────┘
         │     HTTP / REST (JSON) │
         └───────────┬────────────┘
                     ▼
           ┌──────────────────────┐
           │   Node.js + Express  │
           │    (REST API, JWT)   │
           └──────────┬───────────┘
                      ▼
           ┌──────────────────────┐
           │        MySQL         │
           └──────────────────────┘
```

---

## 🛠️ Technologies Used

### 📱 Mobile Application (Customer)

| Technology | Purpose |
|---|---|
| Flutter 3.19.6 | Cross-platform mobile framework |
| Dart 3.3.4 | Programming language |

### 🌐 Web Application (Staff Dashboards)

| Technology | Purpose |
|---|---|
| React.js 18.x | User interface library |
| Tailwind CSS | Styling framework |
| Next.js 14.x | React framework |

### ⚙️ Backend

| Technology | Purpose |
|---|---|
| Node.js v20.13.1 | JavaScript runtime environment |
| Express | REST API framework |
| MySQL 8.0 | Relational database |
| JWT | Token-based authentication |

### 🔧 Development Tools

VS Code · Postman 10.x · MySQL Workbench 8.0 · StarUML 5.0

---

## 🗄️ Database Schema

The database consists of the following main entities:

| Entity | Description |
|---|---|
| User | Authentication and user profiles (username, email, password, phone, avatar, verification status, etc.) |
| Client | Customer accounts linked to User |
| Receptionist | Reception staff accounts linked to User |
| PropertyManager | Property manager accounts linked to User |
| Admin | Administrator accounts linked to User |
| Employees | Hotel employees (name, role, salary, status, hiring date) |
| Chambre | Hotel rooms (name, floor, capacity, price, availability) |
| Reservations | Bookings (room, customer, start date, end date) |
| Payment | Payments (amount, method, date, related reservation) |
| Problems | Reported issues (type, status, message, room, manager, date) |
| Schedule | Employee schedules (employee, role, start, end, manager) |

---

## 🚀 Prerequisites

Make sure the following tools are installed:

- Node.js v20+
- Flutter SDK 3.19+ (Dart 3.3+)
- MySQL 8.0
- Git

---

## 📡 API Endpoints

> **Note:** The following is an indicative list of API endpoints. Actual routes may vary depending on the backend implementation.

### 🔐 Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new customer |
| POST | `/auth/login` | Log in and obtain a JWT token |
| POST | `/auth/forgot-password` | Send a 6-digit verification code by email |
| POST | `/auth/verify-code` | Verify the verification code |
| POST | `/auth/reset-password` | Set a new password |
| GET | `/auth/me` | Get the currently authenticated user |

### 🛏️ Rooms

| Method | Endpoint | Description |
|---|---|---|
| GET | `/chambres` | Get all rooms (filter by type, price, availability) |
| GET | `/chambres/:id` | Get room details |
| POST | `/chambres` | Add a room (Admin) |
| PUT | `/chambres/:id` | Update a room (Admin) |
| DELETE | `/chambres/:id` | Delete a room (Admin) |

### 📅 Reservations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/reservations` | Get all reservations |
| GET | `/reservations/me` | Get the current customer's reservations |
| POST | `/reservations` | Create a reservation |
| PUT | `/reservations/:id` | Update a reservation |
| DELETE | `/reservations/:id` | Cancel a reservation |

### 👥 Users

| Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | Get all users (Admin) |
| POST | `/users` | Add a user (Admin) |
| PUT | `/users/:id` | Update a user |
| DELETE | `/users/:id` | Delete a user (Admin) |

### 💼 Employees, Scheduling & Budget

| Method | Endpoint | Description |
|---|---|---|
| GET | `/employees` | Get all employees (Manager) |
| POST | `/employees` | Add an employee |
| PUT | `/employees/:id` | Update an employee or salary |
| DELETE | `/employees/:id` | Delete an employee |
| GET | `/schedule` | View employee schedules |
| POST | `/schedule` | Create a work shift |
| GET | `/budget` | View budget overview (expenses, salaries, revenue, profit) |

### ⚠️ Reported Issues

| Method | Endpoint | Description |
|---|---|---|
| GET | `/problems` | Get all reported issues |
| POST | `/problems` | Report a new issue |
| DELETE | `/problems/:id` | Delete a reported issue |

---

## 📁 Project Structure

```text
PMS/
│
├── pms-mobile/                 ← Flutter mobile application (Customer)
│   ├── lib/
│   │   ├── core/
│   │   ├── data/
│   │   └── presentation/
│   └── pubspec.yaml
│
├── pms-web/                    ← React web dashboards
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   ├── manager/
│   │   │   └── receptionist/
│   │   └── services/
│   └── package.json
│
├── pms-backend/                ← Node.js + Express API
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   └── config/
│   ├── .env
│   └── package.json
│
└── database/
    └── schema.sql
```

---

## 🖥️ Application Screens

### 📱 Mobile Application (Customer)

| Screen | Description |
|---|---|
| Login | Email and password authentication |
| Registration | Account creation (first name, last name, email, phone, password) |
| Discover | Room categories and top-rated rooms |
| Room Details | Photos, description, price, capacity, and booking button |
| My Reservations | List of customer reservations |
| Profile | Personal information and account actions |
| Edit Profile | Update name, email, phone number, and profile picture |

### 🌐 Web Application (Staff)

| Screen | Role | Description |
|---|---|---|
| Staff Login | All Staff | Email and password authentication |
| Code Verification | All Staff | 6-digit verification code received by email |
| New Password | All Staff | Password reset |
| Administrator Dashboard | Admin | Rooms, reservations, occupancy, and revenue |
| User Management | Admin | User table with update and delete operations |
| Room List / Add Room | Admin | Complete room CRUD operations |
| Reported Issues | Admin | View reported issues |
| Employees | Manager | Employee and salary management |
| Schedule | Manager | Calendar-based staff scheduling |
| Budget | Manager | Financial overview |
| Add Reservation | Receptionist | Booking form with automatic price calculation |
| Reservation List | Receptionist | View, update, and cancel reservations |
| Employee Schedule | Receptionist | View staff working hours |

---

## 🔮 Future Improvements

- Integration with external services (calendars, messaging services).
- Advanced analytics and reporting.
- Customer review and feedback system.
- Integration of an online payment gateway.
- Multilingual support (Arabic / French / English).

---

## 📄 License

This project was developed for academic purposes.

---

## 👨‍💻 Author

**GitHub:** [@yacineaidouni](https://github.com/yacineaidouni)
