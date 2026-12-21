# Haruhay Realty Management System

A web-based Property Management System designed to streamline and centralize the daily operations of Haruhay Realty. The system provides a centralized platform for managing real estate properties, clients, agents, reservations, sales, payments, expenses, financial records, and transaction documents.

The system aims to minimize manual recordkeeping, improve data accuracy, simplify property transactions, and provide better visibility into the company's overall operations.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [System Features](#system-features)
- [User Roles](#user-roles)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Security Features](#security-features)
- [Development Team](#development-team)

---

## Project Overview

Haruhay Realty Management System is designed to address the challenges associated with traditional real estate management processes, particularly the use of scattered spreadsheets, physical logbooks, and manual calculations.

Through a centralized web-based application, the system provides tools for managing property information, monitoring client transactions, processing payments, recording expenses, and tracking important legal documents.

The application follows a role-based access structure to ensure that administrators, treasurers, and real estate agents can access the appropriate features and information based on their responsibilities.

## Objectives

The primary objectives of the system are to:

- Centralize property and client information.
- Simplify property inventory and availability monitoring.
- Improve the management of real estate agents and staff.
- Streamline reservation and sales transactions.
- Automate payment and financial recordkeeping processes.
- Monitor company expenses and financial activities.
- Track the completion of important transaction documents.
- Improve data security through authentication and role-based access control.
- Maintain reliable transaction records and audit trails.

---

## System Features

### 1. Property Management
- Create and manage property records.
- Store property details, including block number, lot number, title number, area, location, and asking price.
- Monitor property availability and transaction status.
- Upload and manage property photographs.
- Update property information.

### 2. Client Management
- Register and manage client information.
- Maintain client transaction records.
- Associate clients with their assigned real estate agents.
- Monitor client-related sales and reservations.

### 3. Agent Management
- Manage real estate agent records.
- Handle agent registration and approval.
- Monitor agent information and assigned clients.
- Provide agents with access to property information and relevant transactions.

### 4. Reservation Management
- Create and monitor property reservations.
- Track reservation statuses.
- Handle reservation expiration.
- Convert reservations into completed sales.
- Monitor available and reserved properties.

### 5. Sales Management
- Record property sales transactions.
- Associate sales with clients, agents, properties, and responsible staff.
- Monitor transaction information.
- Manage sales records and related documents.

### 6. Payment Management
- Record client payments.
- Monitor payment schedules and payment history.
- Track outstanding balances.
- Maintain payment transaction records.
- Support payment reversals while preserving financial history.

### 7. Expense Management
- Record company expenses.
- Monitor expense transactions.
- Maintain financial records for operational expenses.

### 8. Ledger Management
- Maintain financial transaction records.
- Monitor financial activities through ledger entries.
- Support financial accountability and transaction tracking.

### 9. Document Management
Track important documents associated with property sales, including:

- Deed of Sale
- BIR eCAR
- Land Title Transfer
- Tax Declaration

Document statuses include:

- Pending
- In Progress
- Complete

The system also supports document location and notes for additional tracking information.

### 10. Reports and Dashboard
- Present relevant operational and financial information.
- Provide an overview of sales and financial activities.
- Support administrative monitoring and decision-making.

### 11. Administrative Management
- Manage staff and administrative operations.
- Perform authorized record-management operations.
- Monitor system activities through audit records.
- Access administrative features and financial information.

---

## User Roles

The system implements role-based access control (RBAC) with three primary user roles.

| User Role | Responsibilities |
|---|---|
| Administrator | Oversees the system, manages records, monitors operations, and accesses administrative and financial information. |
| Treasurer | Handles client-related financial transactions, payments, expenses, ledger records, and document tracking. |
| Real Estate Agent | Accesses property information, manages assigned clients, and handles agent-related property activities. |

Each role is provided with appropriate access permissions to protect sensitive information and prevent unauthorized operations.

---

## Technology Stack

### Frontend
- **React 19** – JavaScript library for building the user interface.
- **Vite** – Frontend development and build tool.
- **React Router** – Client-side navigation and routing.
- **Axios** – HTTP client for communicating with the backend API.
- **Recharts** – Data visualization and dashboard charts.
- **CSS** – Application styling and responsive layouts.

### Backend
- **Node.js** – JavaScript runtime environment.
- **Express.js 5** – Backend web framework.
- **JWT** – Token-based authentication.
- **bcryptjs** – Password hashing.
- **Multer** – File upload handling.
- **Swagger UI** – API documentation.
- **Helmet** – HTTP security headers.
- **Morgan** – HTTP request logging.
- **express-rate-limit** – API request rate limiting.

### Database
- **PostgreSQL** – Relational database management system.
- **Supabase** – Hosted PostgreSQL database platform.
- **PL/pgSQL** – Database functions, procedures, and triggers.
- **Supabase Storage** – Storage for property photographs.

### Development Tools
- Visual Studio Code
- Git
- GitHub
- Supabase Dashboard
- Draw.io
- DBML

---

## System Architecture

The system follows a three-layer architecture:

### 1. Presentation Layer
The React frontend provides the user interface through which administrators, treasurers, and agents interact with the system.

It handles:
- User interaction and navigation.
- Form submissions and validation.
- Displaying property and transaction information.
- Communicating with the backend API.
- Role-based page access.

### 2. Application Layer
The Node.js and Express backend handles application logic and communication between the frontend and database.

It handles:
- Authentication and authorization.
- API request processing.
- Business logic and validation.
- Database operations.
- Transaction management.
- Error handling and security middleware.

### 3. Database Layer
The PostgreSQL database stores and manages the system's persistent information.

It handles:
- Property and client records.
- Agent and staff information.
- Reservations and sales.
- Payment and expense records.
- Financial ledger entries.
- Transaction documents.
- Audit logs.
- Database-level security and business rules.

### Application Data Flow

```text
+-----------------------------+
|       React Frontend        |
|                             |
| Admin | Treasurer | Agent   |
+--------------+--------------+
               |
               | HTTP Requests
               | JWT Authentication
               v
+-----------------------------+
|       Express Backend       |
|                             |
| Routes                      |
| Controllers                 |
| Middleware                  |
| Repositories                |
| Services                    |
+--------------+--------------+
               |
               | Secure Database Queries
               v
+-----------------------------+
|       PostgreSQL            |
|        Supabase             |
|                             |
| Tables | Functions          |
| Procedures | Triggers       |
| Views | RLS | Audit Logs    |
+-----------------------------+
```

---

## Project Structure

```text
HaruhayManagement/
│
├── backend/
│   ├── certs/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── repositories/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── server.js
│
├── database/
│   ├── 01_foundation_and_properties.sql
│   ├── 02_clients_agents_sales.sql
│   ├── 03_financials_and_ledger.sql
│   ├── 04_document_tracking.sql
│   └── ...
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── index.html
│   └── package.json
│
├── package.json
└── README.md
```

### Important Directories

| Directory | Description |
|---|---|
| `backend/config` | Database connection and backend configuration. |
| `backend/controllers` | Handles incoming requests and application logic. |
| `backend/middleware` | Authentication, authorization, and request-processing middleware. |
| `backend/repositories` | Handles database-access operations. |
| `backend/routes` | Defines API endpoints. |
| `backend/services` | Contains backend service operations. |
| `frontend/src/api` | Contains Axios configuration and API service modules. |
| `frontend/src/components` | Reusable frontend components. |
| `frontend/src/contexts` | Shared application state and authentication context. |
| `frontend/src/pages` | Application pages and dashboards. |
| `frontend/src/routes` | Frontend routing and access control. |
| `frontend/src/styles` | Application stylesheets. |
| `database` | SQL scripts for database structure and business logic. |

---

## Database Design

The application uses PostgreSQL through Supabase as its primary database.

The database is organized into two primary schemas:

- **app** – Contains the application's operational and transactional data.
- **audit** – Contains audit-related records and change history.

The database includes tables for:

- Agents
- Staff
- Clients
- Properties
- Property Photos
- Reservations
- Sales
- Payment Schedules
- Payments
- Ledger Entries
- Cash Accounts
- Expenses
- Documents
- Blacklisted Tokens
- Audit Change Logs

### Advanced Database Features

The database uses PostgreSQL functionality to enforce business rules and maintain data integrity.

These include:

- Stored procedures for controlled database operations.
- User-defined functions for reusable database logic.
- Triggers for automated database operations.
- Views for organized data retrieval.
- Row-Level Security (RLS) for database access restrictions.
- Transaction management for consistent financial operations.
- Audit logging for tracking database changes.
- JSONB snapshots for recording historical record information.

Database operations are designed to preserve important financial records and maintain transaction consistency.

---

## Installation and Setup

### Prerequisites

Before installing the project, ensure that the following are available:

- Node.js
- npm
- Git
- Supabase account
- PostgreSQL database access
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/united-states-of-mischi/HaruhayManagement.git
```

Navigate to the project directory:

```bash
cd HaruhayManagement
```

### 2. Install Backend Dependencies

From the root directory:

```bash
npm install
```

### 3. Install Frontend Dependencies

Navigate to the frontend directory:

```bash
cd frontend
npm install
```

Return to the root directory:

```bash
cd ..
```

### 4. Configure Environment Variables

Create the required environment files:

- `backend/.env`
- `frontend/.env`

Refer to the Environment Configuration section below.

For security reasons, actual credentials and secret keys are
not included in this repository.

### 5. Configure the Database

1. Open your Supabase project.
2. Navigate to the SQL Editor.
3. Review the SQL files inside the `database/` directory.
4. Execute the database scripts in their intended numerical order.
5. Verify that the required tables, functions, procedures, triggers, views, and security policies have been created.

**Important:** Back up existing databases before executing schema changes or scripts that modify or delete records.

---

## Environment Configuration

### Backend Environment Variables

Create a `.env` file inside the `backend` directory.

```env
NODE_ENV=development

PORT=5000

FRONTEND_ORIGIN=http://localhost:5173

DATABASE_URL=your_postgresql_connection_string

JWT_SECRET=your_long_random_secret_key_at_least_30_characters

DB_SSL=true

DB_POOL_MAX=10
```

Additional optional variables:

```env
ENABLE_DOCS=true
TRUST_PROXY=1
```

### Frontend Environment Variables

Create a `.env` file inside the `frontend` directory.

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

**Security Reminder:** Never upload `.env` files, database passwords, JWT secrets, or privileged Supabase credentials to GitHub.

---

## Running the Application

The frontend and backend must be running simultaneously.

### Start the Backend

Open a terminal in the project root directory:

```bash
npm start
```

The backend should run at:

```text
http://localhost:5000
```

### Start the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

Vite will display the local frontend development URL, typically:

```text
http://localhost:5173
```

Open the displayed URL in your browser to access the application.

### Available Frontend Commands

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server. |
| `npm run build` | Creates the production build. |
| `npm run preview` | Previews the production build. |
| `npm run lint` | Runs ESLint checks. |

---

## API Documentation

The backend provides RESTful API endpoints for communication between the frontend and database.

API route groups include:

| API Endpoint | Description |
|---|---|
| `/api/auth` | Staff authentication. |
| `/api/agent-auth` | Agent authentication. |
| `/api/properties` | Property management. |
| `/api/sales` | Sales transactions. |
| `/api/clients` | Client management. |
| `/api/agents` | Agent management. |
| `/api/payments` | Payment operations. |
| `/api/expenses` | Expense management. |
| `/api/ledger` | Financial ledger operations. |
| `/api/documents` | Transaction document management. |
| `/api/admin` | Administrative operations. |
| `/api/reports` | Reporting operations. |
| `/api/staff` | Staff management. |
| `/api/health` | Backend health checks. |

### Swagger Documentation

Swagger UI is available at:

```text
http://localhost:5000/api-docs
```

The documentation is enabled during development and can also be enabled in production through the appropriate environment configuration.

---

## Security Features

The system incorporates multiple security measures to protect application data and prevent unauthorized access.

### Authentication
- JWT-based authentication.
- Password hashing through bcryptjs.
- Separate authentication workflows for staff and agents.
- Token validation for protected API requests.

### Authorization
- Role-based access control.
- Protected frontend routes.
- Backend authentication and authorization middleware.
- PostgreSQL Row-Level Security policies.

### API Security
- Helmet security headers.
- CORS configuration.
- API request rate limiting.
- Input validation and error handling.
- Restricted database operations through controlled backend queries.

### Database Security
- Transaction-based database operations.
- Role-aware database query execution.
- Row-Level Security.
- Audit logging.
- Controlled financial record modifications.

---

## Development Team

This project is developed as an academic system development project for Haruhay Realty.

The development team collaborates on the frontend, backend, database design, system integration, testing, and documentation.

### Repository

GitHub: https://github.com/united-states-of-mischi/HaruhayManagement

---

## Project Status

Haruhay Realty Management System is an ongoing development project.

The repository contains the frontend application, backend API, and database implementation. Features, interfaces, integrations, and documentation may continue to be improved as development progresses.

**Note:** This project is intended for academic and system development purposes. Production deployment requires appropriate testing, security review, and configuration.
