# Flipkart Product Dissection & Database Design

### Business Analysis | Database Schema Design | Entity Relationship Modeling

A comprehensive case study of **Flipkart**, one of India's leading e-commerce and logistics platforms. This project analyzes Flipkart's business model, key product features, real-world problems it solves, and the normalized relational database schema that powers its operations.

---

## Project Overview

Flipkart has transformed online shopping in India by connecting customers, sellers, and logistics networks through a technology-driven platform.

This project dissects the product from both **business** and **database design** perspectives, demonstrating how real-world e-commerce requirements can be translated into a normalized relational database.

---

## Objectives

- Understand Flipkart's business model and ecosystem (including Myntra, Flipkart Wholesale, Flipkart Health+, Ekart Logistics, Shopsy, and Flipkart Minutes)
- Identify real-world problems addressed by the platform
- Analyze key product features
- Design a normalized relational database schema
- Model entity relationships using an ER Diagram
- Demonstrate relational database design principles

---

## Business Problems Solved

- Difficulty in finding the right product across large catalogs
- Concerns around online payment security and payment flexibility
- Delayed deliveries and lack of real-time shipment updates
- Inability to physically inspect product quality before purchase
- Friction in product returns, replacements, and refunds
- Limited growth opportunities for small and local sellers

---

## Key Features

- User Registration, Profiles & Saved Addresses
- Smart Product Search, Filters & AI-Powered Recommendations
- Multiple Secure Payment Methods (UPI, Cards, Net Banking, Wallets, EMI, COD)
- Real-Time Order Tracking via Ekart Logistics
- Customer Ratings & Reviews
- Big Billion Days, Festive & Seasonal Offers
- Multi-Seller Marketplace Support

---

## Database Schema

The normalized relational database schema consists of the following **8 core entities**:

- **Users** (`UserID` PK)
- **Sellers** (`SellerID` PK)
- **Products** (`ProductID` PK, `SellerID` FK)
- **Orders** (`OrderID` PK, `UserID` FK)
- **Order_Items** (`OrderItemID` PK, `OrderID` FK, `ProductID` FK — Bridge Table)
- **Payments** (`PaymentID` PK, `OrderID` FK, `UserID` FK)
- **Shipments** (`ShipmentID` PK, `OrderID` FK — Ekart Logistics)
- **Reviews** (`ReviewID` PK, `UserID` FK, `ProductID` FK)

The schema is designed to efficiently manage customer accounts, seller listings, multi-product orders, payment transactions, Ekart shipment tracking, and customer feedback.

---

## Entity Relationships

Key relationships in the schema include:

- **Users → Orders (1 : Many):** Each user can place multiple orders, and each order is placed by one user.
- **Sellers → Products (1 : Many):** Each seller can list multiple products, and each product is associated with one seller.
- **Orders ↔ Products via Order_Items (Many : Many resolved into two 1 : Many relationships):** One order can contain multiple products, and one product can appear in multiple orders, with quantities and unit prices stored in `Order_Items`.
- **Orders → Payments (1 : Many) & Users → Payments (1 : Many):** Orders are linked to payment transactions, and users can make multiple payments.
- **Orders → Shipments (1 : 1):** Each order is tracked through a shipment record managed by Ekart Logistics.
- **Users → Reviews (1 : Many) & Products → Reviews (1 : Many):** Users can write multiple reviews, and products can receive multiple reviews.

---

## ER Diagram

The following Entity-Relationship (ER) diagram illustrates the normalized database design for the Flipkart platform. It visualizes the 8 core entities, their primary and foreign key attributes, and the relationships supporting user management, seller catalogs, multi-item orders, payments, Ekart logistics tracking, and product reviews.

![Flipkart ER Diagram](<Flipkart E-Commerce ER Diagram.png>)

---

## Tools & Concepts Used

- Database Design & Normalization
- Entity-Relationship (ER) Modeling
- Relational Database & SQL Concepts
- Business Analysis
- Product Dissection
- Google Docs / Word & PDF Documentation

---

## Repository Contents

| File | Description |
|------|-------------|
| `README.md` | Project overview and documentation |
| `Flipkart-Product-Dissection-Database-Design.pdf` | Complete product dissection and database design report |
| `Flipkart E-Commerce ER Diagram.png` | Normalized Entity-Relationship diagram |

---

## Skills Demonstrated

- Product Thinking
- Business Analysis
- Database Design
- Relational Schema Modeling
- ER Diagram Design
- Technical Documentation

---

## Disclaimer

This project is created for educational and portfolio purposes. Flipkart and its associated brands are registered trademarks of their respective owners. The database schema presented here is a conceptual design based on publicly available information and is not the company's actual production database.

---

## Author

**Waditake Kalpana Bhagwat**

Aspiring Data Analyst & AI/ML Grad Student | Python | SQL | Excel | Power BI | Tableau

Feel free to connect and share your feedback!
