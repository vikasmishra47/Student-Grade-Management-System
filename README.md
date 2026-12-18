# Student Grade Management System

[![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?logo=java&logoColor=white)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![MySQL](https://img.shields.io/badge/Database-MySQL%20%2F%20JDBC-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Java Swing desktop application backed by MySQL (JDBC) for managing teacher accounts, student subject marks, grade calculations, and printable academic transcripts.

## Key Features

- **Role-Based Login (`LoginPanel`)**: Separate **Admin** and **Teacher** sign-in flows with live MySQL database connectivity status and show-password toggle.
- **Admin Dashboard (`AdminPanel`)**:
  - Add new teacher accounts (`users` table) and automatically provision a dedicated student marks table (`<username>`) for each teacher.
  - Update teacher full name, username (with automatic table rename), or password.
  - Delete teacher accounts along with their student marks table, plus a live sorted `JTable` view (`User Data Table`).
- **Teacher Dashboard (`UserPanel`, `ManagePanel`)**:
  - Add student records with roll number (`0–40`) and six subject scores (`0–100`): Bangla, English, Math, General Knowledge, Religion, and Social Science.
  - Edit individual subject marks per student roll number and delete student records, synchronized with a live `JTable` view (`Student Data Table`).
- **Academic Transcript & Printing (`PrintPanel`)**:
  - Generate formatted mark sheets with average grade calculation (`A` >= 90, `B` >= 80, `C` >= 70, `D` >= 60, else `F`) and print directly via Java Swing `JTextArea.print()`.

## System Architecture

```mermaid
flowchart TB
    MAIN["Main (Entry Point)"] --> GUI["gui (Singleton JFrame Container)"]
    GUI --> LOGIN["LoginPanel<br/>(Admin & Teacher Auth + Connection Status)"]

    LOGIN -->|"Role: Admin"| ADMIN["AdminPanel<br/>(Teacher CRUD + Table Provisioning)"]
    LOGIN -->|"Role: Teacher"| USER["UserPanel<br/>(Navigation Hub)"]

    USER -->|"Manage"| MANAGE["ManagePanel<br/>(Student Marks CRUD + Input Validation)"]
    USER -->|"Mark Sheet"| PRINT["PrintPanel<br/>(Grade Calculation + Transcript Print)"]

    ADMIN -->|"Live View"| USRTBL["JFrame + JTable (User Data Table)"]
    MANAGE -->|"Live View"| STUTBL["JFrame + JTable (Student Data Table)"]

    LOGIN -->|"JDBC (localhost/test)"| DB[("MySQL Database: test")]
    ADMIN -->|"PreparedStatement / DDL"| DB
    MANAGE -->|"PreparedStatement"| DB
    PRINT -->|"PreparedStatement"| DB
```

## Authentication & Grading Workflow

```mermaid
sequenceDiagram
    autonumber
    actor U as Admin / Teacher
    participant LP as LoginPanel
    participant AP as AdminPanel
    participant MP as ManagePanel
    participant PP as PrintPanel
    participant DB as MySQL (test)

    U->>LP: Select role (Admin / Teacher) & enter credentials
    LP->>DB: SELECT from admins / users
    DB-->>LP: Authenticated record

    alt Admin Role
        LP->>AP: Switch frame to AdminPanel + load User Data Table
        U->>AP: Add / Edit / Delete Teacher
        AP->>DB: INSERT/UPDATE/DELETE users + CREATE/RENAME/DROP teacher table
    else Teacher Role
        LP->>MP: Navigate via UserPanel -> ManagePanel
        U->>MP: Add or update marks (0-100) by Roll No (0-40)
        MP->>DB: INSERT / UPDATE <teacher_username> table
        U->>PP: Open Mark Sheet -> Select Roll -> Make & Print
        PP->>DB: SELECT * FROM <teacher_username> WHERE roll = ?
        PP-->>U: Render transcript & send to printer
    end
```

## Database Schema

Imported from [`test.sql`](test.sql):

```mermaid
erDiagram
    ADMINS {
        int id PK
        varchar username
        mediumtext password
    }

    USERS {
        int id PK
        varchar username
        varchar name
        mediumtext password
    }

    TEACHER_STUDENT_TABLE {
        int roll PK "0-40 unique per teacher table"
        varchar name
        int bangla
        int english
        int math
        int gk
        int religion
        int science
    }

    USERS ||--o{ TEACHER_STUDENT_TABLE : "owns per-username table (e.g. arif, reema)"
```

## Repository Structure

```text
Student-Grade-Management-System/
├── src/
│   ├── Main.java              # Application entry point
│   ├── gui.java               # Singleton JFrame window manager
│   ├── LoginPanel.java        # Admin/Teacher login & JDBC connectivity check
│   ├── AdminPanel.java        # Teacher account CRUD & dynamic table management
│   ├── UserPanel.java         # Teacher home navigation panel
│   ├── ManagePanel.java       # Student marks CRUD & validation
│   └── PrintPanel.java        # Grade calculation & transcript printing
├── test.sql                   # Sample MySQL schema & seed data (database: test)
├── build.bat                  # Windows compile/run helper script
├── .gitignore
└── LICENSE                    # MIT License
```

## Getting Started

### Prerequisites

- **Java JDK 11+** (verified compiling on **JDK 17**)
- **MySQL / MariaDB** running locally on `localhost:3306`
- **MySQL Connector/J** JDBC driver JAR (matching `com.mysql.jdbc.Driver` / Connector/J 5.1.x or 8.x)

### 1. Import Database

Create a database named `test` in MySQL and import [`test.sql`](test.sql):

```sql
CREATE DATABASE IF NOT EXISTS test;
USE test;
SOURCE test.sql;
```

> The application connects to `jdbc:mysql://localhost/test` with username `root` and an empty password (`""`). Update the connection URL/credentials in the `src/*.java` panels if your local MySQL configuration differs.

### 2. Default Seed Accounts (`test.sql`)

| Role | Username | Password | Student Table |
| --- | --- | --- | --- |
| **Admin** | `admin` | `1212` | — |
| **Teacher** | `arif` | `1` | `arif` |
| **Teacher** | `reema` | `2` | `reema` |

### 3. Compile & Run

Place `mysql-connector-java.jar` at `src/mysql.jar` (gitignored), then run:

```bash
mkdir -p out
javac -d out src/*.java
java -cp "out:src/mysql.jar" Main
```

On Windows PowerShell / CMD (or use `build.bat`):

```powershell
mkdir out -Force
javac -d out src\*.java
java -cp "out;src\mysql.jar" Main
```

## License

This project is licensed under the [MIT License](LICENSE).
