# AgriEdge-Order-Management-System
Salesforce-based Agriculture Order Management System
# 🌾 AgriEdge – Salesforce-Driven Order Management System

A Salesforce-based Order Management System designed for **AgriEdge Or-Mange Ltd.** to streamline agricultural customer orders, order processing, payment tracking, inventory monitoring and shipment management.

---

## 📌 Project Overview

AgriEdge is a Salesforce CRM application developed to centralize agricultural business operations.

The solution uses Salesforce custom objects, Apex programming, declarative automation, formula fields, validation rules, reports and dashboards to improve order management and operational visibility.

## 🎯 Project Objectives

- Centralize customer order management.
- Manage agricultural products and order items.
- Automate order total and discount calculations.
- Track order and payment statuses.
- Monitor inventory stock levels and restocking alerts.
- Manage shipment records and tracking information.
- Automate order-related and inventory-related tasks.
- Provide reports and dashboards for management.
- Implement user access control and Field-Level Security.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Salesforce Developer Edition | CRM and application platform |
| Salesforce Lightning Experience | User interface |
| Apex | Business logic and triggers |
| SOQL | Salesforce data queries |
| Process Builder | Order task automation |
| Flow Builder | Scheduled inventory monitoring |
| Salesforce Reports | Business data analysis |
| Salesforce Dashboards | Management visualization |

## 🏗️ Salesforce Data Model

The project uses four major custom objects:

| Custom Object | API Name | Purpose |
|---|---|---|
| AgriEdge Order | `AgriEdge_Order__c` | Customer order management |
| AgriEdge OrderItem | `AgriEdge_OrderItem__c` | Product and quantity details |
| AgriEdge Inventory | `AgriEdge_Inventory__c` | Inventory stock monitoring |
| AgriEdge Shipment | `AgriEdge_Shipment__c` | Shipment and tracking management |

Standard Salesforce objects such as Account, Contact, Product and Task are also used.

### Key Relationships

- AgriEdge Order → Account
- AgriEdge OrderItem → AgriEdge Order
- AgriEdge OrderItem → Product
- AgriEdge Inventory → Product
- AgriEdge Shipment → AgriEdge Order

## ⚙️ Key Features

### 1. Order Management
- Create and manage customer orders.
- Track order statuses.
- Track payment statuses.
- Calculate order totals using Apex automation.
- Calculate discounted totals using formula fields.

### 2. OrderItem Management
- Associate products with customer orders.
- Maintain product quantities and unit prices.
- Automatically calculate item total prices.
- Update parent order totals through Apex automation.

### 3. Inventory Monitoring
- Maintain product stock quantities.
- Configure reorder levels.
- Calculate stock status using formula fields.
- Generate restocking alerts.
- Create inventory restocking tasks through scheduled Flow automation.

### 4. Shipment Management
- Maintain shipment records.
- Associate shipments with AgriEdge orders.
- Store carrier and tracking information.
- Manage shipment status.

### 5. Automation
- Process Builder automation for order-related task creation.
- Apex triggers for order processing and order total updates.
- Scheduled Flow for inventory monitoring and restocking task creation.
- Apex asynchronous processing for payment confirmation email logic.

### 6. Security
- Salesforce roles and profiles.
- User management.
- Field-Level Security.
- Validation rules.

### 7. Reports and Dashboard

Three reports were created:

1. AgriEdge Order Status Report
2. AgriEdge Payment Status Report
3. AgriEdge Inventory Stock Monitoring

The **AgriEdge Management Dashboard** includes:

- Inventory Monitoring table.
- Order Status Overview chart.
- Payment Status Overview chart.

## 🧠 Apex Implementation

Important Apex components include:

| Apex Component | Responsibility |
|---|---|
| `AgriEdgeOrderTrigger` | Processes selected order status and payment changes |
| `OrderItemTrigger` | Invokes order status and total update logic |
| `OrderStatusUpdater` | Updates order status |
| `OrderTotalUpdater` | Calculates parent order totals |
| `AgriEdgeOrderShipmentHelper` | Handles selected shipment processing logic |
| `OrderTaskCreator` | Creates order-related tasks |
| `OrderEmailQueue` | Queueable payment email processing |
| `OrderEmailSender` | Handles payment confirmation email logic |

The project also includes Apex test classes.

**Overall Apex code coverage achieved: 80%.**

## 🧪 Testing and Verification

The following functionality was tested or verified:

| Test | Result |
|---|---|
| Custom object creation | Completed |
| Formula field calculations | Verified |
| Inventory validation rule | Verified |
| OrderItem creation | Verified |
| Automatic order total update | Verified |
| Order status automation | Verified |
| Shipment relationship | Verified |
| Process Builder task creation | Verified |
| Inventory restocking task creation | Tested |
| Reports and dashboard | Verified |
| Overall Apex code coverage | 80% |

### Sample Test Records

**Order: ORD-0005**

| Field | Value |
|---|---|
| Customer | Babu |
| Order Status | Processing |
| Payment Status | Pending |
| Total Amount | $500 |
| Discounted Total | $450 |

**OrderItem: ORD-0005 Test Item**

| Field | Value |
|---|---|
| Product | Wheat Seeds |
| Quantity | 1 |
| Unit Price | $500 |
| Total Price | $500 |

**Shipment: ASH-0004**

- Related Order: ORD-0005
- Status: Pending
- Tracking Number: `TEST_a06fj00000S6Lo1AAF`

## 📸 Project Screenshots

Screenshots of the Salesforce implementation will be maintained in the `screenshots/` directory.

Suggested categories:

- Salesforce Application
- Custom Objects and Relationships
- Order Management
- Inventory Monitoring
- Apex Classes and Triggers
- Process Builder and Flow
- Reports and Dashboard
- Apex Test Results

## 📁 Repository Structure

```text
AgriEdge-Order-Management-System/
│
├── README.md
├── docs/
│   ├── Project_Report.docx
│   ├── Project_Report.pdf
│   ├── Architecture_Diagram.png
│   └── ER_Diagram.png
│
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           ├── triggers/
│           ├── objects/
│           ├── flows/
│           └── permissionsets/
│
├── screenshots/
│   ├── application/
│   ├── orders/
│   ├── inventory/
│   ├── automation/
│   └── reports-dashboard/
│
└── test-results/
    ├── Apex_Test_Results.png
    └── Code_Coverage.png
```

*The structure represents the planned repository organization. Add only files that have actually been exported or created.*

## 🚀 Future Enhancements

The following capabilities are planned for future development:

- Automatic inventory deduction when order items are processed.
- Stock availability checks before order confirmation.
- Integration with customer service channels such as email, phone and online portals.
- Project-specific Batch Apex processing.
- Advanced shipment tracking and notifications.
- Additional management analytics.

**Note:** Automatic inventory deduction has not been implemented or verified. The first scheduled inventory Flow execution is also pending verification.

## 👨‍💻 Author

**Surada Naveen**  
B.Tech – Computer Science and Engineering  
Anil Neerukonda Institute of Technology & Sciences

## 🔗 Project Repository

[AgriEdge – Salesforce Order Management System](https://github.com/suradanaveen23cse-dev/AgriEdge-Order-Management-System)

## 📚 References

- [Salesforce Developer Documentation](https://developer.salesforce.com/docs)
- [Salesforce Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/)
- [Salesforce Trailhead](https://trailhead.salesforce.com/)

---

**AgriEdge – Streamlining Agricultural Order Management with Salesforce.**
