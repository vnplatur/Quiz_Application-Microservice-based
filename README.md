## Quiz Application (Microservices – Learning Project)

A Quiz Application built using Spring Boot Microservices Architecture to understand service-to-service communication, loose coupling, and scalable system design.

This project demonstrates how independent microservices interact using REST APIs, following modern backend architectural principles.

### Project Overview

This application is designed as a learning project to explore:

Microservices architecture

Service-to-service communication

REST API integration

Scalable backend design

Independent service deployment

Each microservice is built using Spring Boot and communicates with other services via REST APIs.

### Architecture

The system is divided into independent microservices:

Quiz Service – Manages quiz creation and quiz logic

Question Service – Handles question storage and retrieval

API Gateway (Optional) – Routes requests to appropriate services

Eureka Server (Optional) – Service discovery

MongoDB / MySQL – Database layer

### Communication Flow

Client sends request to Quiz Service.

Quiz Service fetches questions from Question Service using REST API.

Services interact independently while maintaining loose coupling.

### Tech Stack

Java

Spring Boot

Spring Web

Spring Data JPA / MongoDB

REST APIs

Eureka Server (Service Discovery)

Maven

Postman (API Testing)

### Project Structure
quiz-microservices/
│
├── quiz-service/
├── question-service/
├── eureka-server/ 
├── api-gateway/  
└── README.md


Each service runs independently on different ports.

⚙️ How to Run

1 Start Eureka Server

2 Start Question Service

3 Start Quiz Service

4 Start API Gateway

3️⃣ Test APIs

Use Postman or browser to test endpoints.
