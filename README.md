# 💳 Stripe Payment Integration System

A scalable and secure **Stripe Payment Integration System** built using **Java Spring Boot** in a **microservices architecture**. This project focuses on payment session creation, webhook handling, and API security.

---

## 🚀 Features

- 🔹 Secure **Stripe Create Session** implementation for payment initiation  
- 🔹 Real-time **webhook handling** for payment event processing  
- 🔹 **HmacSHA256-based authentication** to ensure data integrity  
- 🔹 **Spring Security integration** for API protection  
- 🔹 **Redis caching** for optimized performance  
- 🔹 Modular **validation framework** for flexible business rules  
- 🔹 Centralized **exception handling** for consistent error responses  
- 🔹 Clean and scalable **microservices architecture**

---

## 🛠️ Tech Stack

- **Language:** Java  
- **Backend:** Spring Boot, Spring Security, Microservices, Spring JDBC  
- **API Integration:** Stripe API, REST APIs, Webhooks, JSON  
- **Database:** MySQL  
- **Caching:** Redis  
- **Testing:** JUnit, Mockito  
- **Build Tool:** Maven  
- **Version Control:** Git, GitHub  

---

## 🏗️ Architecture Overview

- **stripe-provider-service:** Handles Stripe API integration (Create Session)  
- **payment-validation-service:** Manages validation rules and business logic  
- **Redis Cache:** Stores frequently accessed validation parameters  
- **Secure APIs:** Protected using HmacSHA256 & Spring Security  

---

## 🔐 Security

- HmacSHA256 request signature validation  
- Spring Security for endpoint protection  
- Basic Authentication for external API communication  

---

## ⚙️ Setup & Run

```bash
# Clone the repository
git clone https://github.com/thirumalai704/STRIPE-PROVIDER-SERVICE.git

# Navigate to project
cd STRIPE-PROVIDER-SERVICE

# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
