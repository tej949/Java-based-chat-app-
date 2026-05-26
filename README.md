# Private Chat App — Real-Time Messaging Backend

A scalable real-time chat application backend built using Java Spring Boot, WebSockets, and MySQL. The system supports secure user authentication, private messaging, chat history retrieval, and real-time bidirectional communication using STOMP over WebSockets.

---

## 🚀 Features

* 🔐 User Registration & Authentication
* 💬 Real-Time Private Messaging using WebSockets
* 📡 STOMP-based Bidirectional Communication
* 🗂️ Chat History Retrieval
* 👥 User Search & Conversation Tracking
* 🛢️ MySQL Database Integration
* ⚙️ Environment-Based Configuration (Dev / Prod)
* 🔄 RESTful APIs for User & Message Management
* 🌐 CORS Configuration for Frontend Integration

---

## 🛠️ Tech Stack

### Backend

* Java 17
* Spring Boot 3
* Spring Web
* Spring Data JPA
* Spring WebSocket
* STOMP Protocol

### Database

* MySQL

### Tools & Build

* Maven
* Lombok
* Git & GitHub

### Frontend

* React.js (separate frontend repository)

---

## 📂 Project Structure

```bash
private-chat-app/
│
├── src/main/java/com/chatapp/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── entities/
│   ├── DTO/
│   ├── payloads/
│   ├── helpers/
│   └── configs/
│
├── src/main/resources/
│   ├── application.properties
│   ├── application-dev.properties
│   └── application-prod.properties
│
├── pom.xml
└── README.md
```

---

## 🧠 Core Functionalities

### Authentication & User Management

* Session-based login system
* User registration and profile management
* User search functionality

### Real-Time Messaging

* WebSocket endpoint configuration
* Private one-to-one messaging
* Instant message delivery
* Persistent message storage

### Chat Management

* Retrieve user conversations
* Load complete chat history
* Track active chat sessions

---

## 🔌 REST API Endpoints

### User APIs

| Method | Endpoint                    | Description        |
| ------ | --------------------------- | ------------------ |
| POST   | `/api/v1/register`          | Register new user  |
| POST   | `/api/v1/login`             | User login         |
| GET    | `/api/v1/getUser/{id}`      | Fetch user details |
| GET    | `/api/v1/search/{username}` | Search users       |

### Messaging APIs

| Method | Endpoint                                          | Description         |
| ------ | ------------------------------------------------- | ------------------- |
| GET    | `/api/v1/chatStarted`                             | Fetch active chats  |
| GET    | `/api/v1/get-my-message/{id}`                     | Fetch user messages |
| GET    | `/api/v1/get-our-message/{senderId}/{receiverId}` | Fetch conversation  |
| POST   | `/api/v1/addMessage`                              | Send message        |

---

## ⚡ WebSocket Configuration

| Feature          | Value                 |
| ---------------- | --------------------- |
| Endpoint         | `/ws`                 |
| Send Destination | `/app/chat`           |
| Receive Queue    | `/user/queue/message` |
| Protocol         | STOMP                 |

---

## 🛢️ Database Models

### User

```java
id
username
password
image
joinDate
```

### Message

```java
id
sender
receiver
content
timestamp
```

---

## ⚙️ Configuration

Example MySQL Configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/private-chat-app
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

---

## ▶️ Running the Application

### Prerequisites

* Java 17+
* Maven
* MySQL

### Steps

```bash
git clone <repository-url>
cd private-chat-app

mvn clean install
mvn spring-boot:run
```

Backend runs on:

```bash
http://localhost:1234
```

---

## 🌐 Frontend Integration

The frontend application is built separately using React.js and communicates with:

* REST APIs
* WebSocket endpoint (`/ws`)

CORS support is enabled for seamless frontend-backend communication.

---

## 🎯 Engineering Highlights

* Real-time communication architecture
* Backend API design using Spring Boot
* WebSocket-based messaging system
* Persistent relational database design
* Scalable service-oriented backend structure
* Environment-aware application configuration

---

## 🚀 Future Enhancements

* JWT Authentication
* Group Chat Support
* Message Encryption
* Media/File Sharing
* Online Presence Indicators
* Push Notifications
* Docker Deployment
* Kubernetes Scaling

---

## 👨‍💻 Author

**Tejomai Vallem**
Backend Engineering | Real-Time Systems | Java Spring Boot

---