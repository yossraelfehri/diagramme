# PFE Diagrams — Intelligent Real Estate Management Platform (NEXFLOW)

> All diagrams are written in **Mermaid** syntax.  
> To render them: paste into [mermaid.live](https://mermaid.live), or use VS Code with the Mermaid extension, or import into draw.io.

---

## Table of Contents

1. [Global Class Diagram](#1-global-class-diagram)
2. [Global Use Case Diagram](#2-global-use-case-diagram)
3. [Layered Architecture Diagram](#3-layered-architecture-diagram)
4. [Sprint 1 — Use Case Diagrams](#4-sprint-1--use-case-diagrams)
5. [Sprint 1 — Sequence Diagrams](#5-sprint-1--sequence-diagrams)
6. [Sprint 1 — Class Diagram](#6-sprint-1--class-diagram)
7. [Sprint 2 — Use Case Diagrams](#7-sprint-2--use-case-diagrams)
8. [Sprint 2 — Sequence Diagrams](#8-sprint-2--sequence-diagrams)
9. [Sprint 2 — Class Diagram](#9-sprint-2--class-diagram)
10. [Sprint 3 — Use Case Diagrams](#10-sprint-3--use-case-diagrams)
11. [Sprint 3 — Sequence Diagrams](#11-sprint-3--sequence-diagrams)
12. [Sprint 3 — Class Diagram](#12-sprint-3--class-diagram)
13. [Sprint 4 — Use Case Diagrams](#13-sprint-4--use-case-diagrams)
14. [Sprint 4 — Sequence Diagrams](#14-sprint-4--sequence-diagrams)
15. [Sprint 4 — Final Global Class Diagram](#15-sprint-4--final-global-class-diagram)

---

## 1. Global Class Diagram

> Based on `classDig_drawio.png` — reproduced in Mermaid.

```mermaid
classDiagram
    class User {
        +id : int
        +name : string
        +email : string
        +password : string
        +phone : string
        +register()
        +login()
        +logout()
        +resetPassword()
        +viewAllProperties()
        +searchPropertyByLocation(location)
        +searchPropertyByPrice(min, max)
        +filterPropertyByType(type)
        +updateProfile()
    }

    class Tenant {
        +createReservationRequest(property, startDate, endDate)
        +confirmReservation(reservationId)
        +viewMyReservations()
        +cancelReservation(reservationId)
    }

    class Buyer {
        +submitPurchaseRequest(propertyId)
        +trackPurchaseStatus(purchaseId)
    }

    class PropertyOwner {
        +addProperty(title, price, location, description)
        +updateProperty(propertyId)
        +deleteProperty(propertyId)
        +viewPropertyReservations(propertyId)
        +acceptReservation(reservationId)
        +rejectReservation(reservationId)
    }

    class RealEstateAgent {
        +validateProperty(propertyId)
        +assistReservationProcess(reservationId)
        +assistPurchaseProcess(purchaseId)
    }

    class Administrator {
        +viewUsers()
        +updateUserRole(userId, role)
        +deleteUser(userId)
        +generateContract(reservationId)
        +recordPayment(contractId, amount)
        +trackPayment(paymentId)
        +viewDashboardKPIs()
        +receiveAlerts()
    }

    class AIChatbot {
        +answerPropertyQuery()
        +retrieveReservationStatus(userId)
        +retrievePurchaseStatus(userId)
        +providePropertyInsights(ownerId)
    }

    class Property {
        +id : int
        +title : string
        +description : string
        +location : string
        +price : float
        +type : string
        +status : string
        +addImage()
        +updateAvailability()
    }

    class Reservation {
        +id : int
        +startDate : date
        +endDate : date
        +status : string
        +calculateTotalPrice()
        +changeStatus(newStatus)
    }

    class Purchase {
        +id : int
        +requestDate : date
        +status : string
        +updateStatus(newStatus)
    }

    class Contract {
        +id : int
        +type : string
        +creationDate : date
        +status : string
        +generatePDF()
        +activateContract()
    }

    class Payment {
        +id : int
        +amount : float
        +paymentDate : date
        +status : string
        +validatePayment()
    }

    User <|-- Tenant
    User <|-- Buyer
    User <|-- PropertyOwner
    User <|-- RealEstateAgent
    User <|-- Administrator

    AIChatbot ..> User : assists

    Tenant --> Reservation : creates
    Reservation --> Property : concerns
    Reservation --> Contract : generates
    Contract --> Payment : includes

    Buyer --> Purchase : makes
    Purchase --> Property : isPurchasedBy
    Purchase --> Contract : generates

    PropertyOwner --> Property : owns

    Administrator ..> User : checks
    Administrator ..> Property : checks
    RealEstateAgent ..> Reservation : receives
    RealEstateAgent ..> Purchase : receives
```

---

## 2. Global Use Case Diagram

```mermaid
graph LR
    User(["👤 User\n(Tenant/Buyer)"])
    Owner(["👤 Property Owner"])
    Agent(["👤 Real Estate Agent"])
    Admin(["👤 Administrator"])
    Bot(["🤖 AI Chatbot"])

    subgraph System["Real Estate Management Platform"]
        UC1([Search property])
        UC2([Consult property])
        UC3([Manage Rent])
        UC4([Manage purchase])
        UC5([Manage property])
        UC6([Monitor purchase\nand reservation])
        UC7([Manage contract\nand finance])
        UC8([Manage profile])
        UC9([Interact with\nthe chatbot])
        UC10([Manage user\nand role])
        UC11([Manage contract])
        UC12([Manage transaction])
        UC13([Supervise chatbot])
        UC14([Manage property\nand category])
        AUTH([authenticate])
        PAY([Manage payment])
    end

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC8
    User --> UC9
    User --> AUTH

    Owner --> UC5
    Owner --> UC6
    Owner --> UC7
    Owner --> UC8
    Owner --> UC9
    Owner --> AUTH

    Agent --> UC5
    Agent --> UC6
    Agent --> UC7
    Agent --> UC9
    Agent --> AUTH

    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
    Admin --> AUTH

    Bot --> UC9

    UC3 -.->|include| AUTH
    UC4 -.->|include| AUTH
    UC5 -.->|include| AUTH
    UC7 -.->|include| PAY
    PAY -.->|include| AUTH
```

---

## 3. Layered Architecture Diagram

```mermaid
graph TB
    subgraph Presentation["🖥️ Presentation Layer"]
        WEB[Web Interface\nHTML/CSS/JS]
        DASH[Admin Dashboard]
        CHAT[AI Chatbot UI]
    end

    subgraph Logic["⚙️ Business Logic Layer"]
        PM[Property Management]
        RM[Reservation Management]
        PUR[Purchase Management]
        CM[Contract Handling]
        PAY[Payment Processing]
        WF[Workflow Automation\nDeluge Scripts]
    end

    subgraph Integration["🔗 Integration Layer (api-proxy.js)"]
        PROXY[Node.js Express Proxy]
        OAUTH[OAuth 2.0 Token Manager]
        SESS[Session Manager]
        IMG[Image Proxy\nCORS Workaround]
    end

    subgraph Data["🗄️ Data Layer"]
        ZC[Zoho Creator\nForms & Reports]
        CRM[Zoho CRM\nUsers & Clients]
        BOOKS[Zoho Books\nPayments & Invoices]
        CONTR[Zoho Contracts\nAgreements]
    end

    subgraph AI["🤖 AI Module"]
        GROQ[Groq API\nLLaMA 3.1 8B]
        ANALYTICS[Zoho Analytics\nDashboard KPIs]
        ACTIONS[Admin Action Engine\nLIST/APPROVE/DELETE]
    end

    Presentation --> Integration
    Integration --> Logic
    Logic --> Data
    Integration --> AI
    AI --> Data
```

---

## 4. Sprint 1 — Use Case Diagrams

### 4.1 General Use Case Diagram — Sprint 1

```mermaid
graph LR
    User(["👤 User"])
    Admin(["👤 Administrator"])

    subgraph Sprint1["Sprint 1 — Authentication & User Management"]
        AUTH([Authenticate])
        SIGNUP([Sign Up])
        LOGIN([Login])
        LOGOUT([Logout])
        RESET([Reset Password])
        PROFILE([Manage Profile])
        CONSULT_P([Consult Profile])
        MODIFY_P([Modify Profile])
        USER_MGMT([Manage Users])
        CONSULT_U([Consult Users])
        MODIFY_U([Modify User])
        DELETE_U([Delete User])
        SEARCH_U([Search User])
    end

    User --> AUTH
    AUTH -.->|include| LOGIN
    AUTH -.->|include| SIGNUP
    AUTH -.->|include| LOGOUT
    AUTH -.->|include| RESET
    User --> PROFILE
    PROFILE -.->|include| CONSULT_P
    PROFILE -.->|include| MODIFY_P

    Admin --> AUTH
    Admin --> USER_MGMT
    USER_MGMT -.->|include| CONSULT_U
    USER_MGMT -.->|include| MODIFY_U
    USER_MGMT -.->|include| DELETE_U
    USER_MGMT -.->|include| SEARCH_U
```

### 4.2 Refined Use Case — Profile Management

```mermaid
graph LR
    User(["👤 User"])

    subgraph Profile["Profile Management"]
        CP([Consult Profile])
        MP([Modify Profile])
        AUTH([authenticate])
    end

    User --> CP
    User --> MP
    CP -.->|include| AUTH
    MP -.->|include| AUTH
    MP -.->|extend| CP
```

### 4.3 Refined Use Case — User Management (Admin)

```mermaid
graph LR
    Admin(["👤 Administrator"])

    subgraph UserMgmt["User Management"]
        CU([Consult Users])
        SU([Search User])
        MU([Modify User])
        DU([Delete User])
        AUTH([authenticate])
    end

    Admin --> CU
    Admin --> SU
    Admin --> MU
    Admin --> DU
    CU -.->|include| AUTH
    SU -.->|extend| CU
    MU -.->|include| CU
    DU -.->|include| CU
```

---

## 5. Sprint 1 — Sequence Diagrams

### 5.1 Authentication Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Proxy as api-proxy.js\n(Node.js)
    participant ZohoCreator as Zoho Creator\n(Add_User / All_Users)
    participant Session

    User->>Frontend: Fill Login Form (email, password)
    Frontend->>Proxy: POST /api/login {email, password}
    Proxy->>ZohoCreator: GET /report/All_Users?criteria=(Email=="${email}")
    ZohoCreator-->>Proxy: User record {ID, ID1, Role, ...}
    Proxy->>Proxy: Validate password hash
    alt Valid credentials
        Proxy->>Session: createUserSession(req, user)
        Session-->>Proxy: Session stored
        Proxy-->>Frontend: 200 OK {user, role}
        Frontend-->>User: Redirect to Dashboard
    else Invalid credentials
        Proxy-->>Frontend: 401 Unauthorized
        Frontend-->>User: Show error message
    end
```

### 5.2 Modify Profile Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Proxy as api-proxy.js
    participant ZohoCreator as Zoho Creator

    User->>Frontend: Click "Edit Profile"
    Frontend->>Proxy: GET /api/profile
    Proxy->>ZohoCreator: GET /report/All_Users/{userId}
    ZohoCreator-->>Proxy: User record
    Proxy-->>Frontend: User data
    Frontend-->>User: Display editable form

    User->>Frontend: Update fields & Submit
    Frontend->>Proxy: PUT /api/profile {name, phone, ...}
    Proxy->>ZohoCreator: PATCH /report/All_Users/{userId}
    ZohoCreator-->>Proxy: 200 OK / code 3000
    Proxy-->>Frontend: Success
    Frontend-->>User: Show success message
```

### 5.3 Delete User Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Frontend
    participant Proxy as api-proxy.js
    participant ZohoCreator as Zoho Creator\n(All_Users)

    Admin->>Frontend: Click "Delete" on user [ID]
    Frontend-->>Admin: Confirmation dialog
    Admin->>Frontend: Confirm deletion
    Frontend->>Proxy: DELETE /api/admin/users/{userId}
    Proxy->>Proxy: zohoDeleteByCriteria("All_Users", userId)
    Proxy->>ZohoCreator: DELETE /report/All_Users?criteria=(ID1=="${userId}")
    ZohoCreator-->>Proxy: 200 OK / code 3000
    Proxy-->>Frontend: {success: true}
    Frontend-->>Admin: User removed from list
```

---

## 6. Sprint 1 — Class Diagram

```mermaid
classDiagram
    class User {
        +id : int
        +name : string
        +email : string
        +password : string
        +phone : string
        +role : string
        +register()
        +login()
        +logout()
        +resetPassword()
        +updateProfile()
    }

    class Administrator {
        +viewUsers()
        +updateUserRole(userId, role)
        +deleteUser(userId)
    }

    class Session {
        +userId : string
        +userId1 : string
        +userEmail : string
        +userRole : string
        +createdAt : date
    }

    User <|-- Administrator
    User "1" --> "1" Session : creates
```

---

## 7. Sprint 2 — Use Case Diagrams

### 7.1 General Use Case Diagram — Sprint 2

```mermaid
graph LR
    Owner(["👤 Property Owner"])
    User(["👤 User"])
    Agent(["👤 Real Estate Agent"])
    Admin(["👤 Administrator"])

    subgraph Sprint2["Sprint 2 — Property Management"]
        ADD_P([Add Property])
        MOD_P([Modify Property])
        DEL_P([Delete Property])
        VIEW_P([View All Properties])
        SEARCH_P([Search Property])
        FILTER_P([Filter by Type])
        VAL_P([Validate Property])
        REJ_P([Reject Property])
        AUTH([authenticate])
    end

    Owner --> ADD_P
    Owner --> MOD_P
    Owner --> DEL_P
    User --> VIEW_P
    User --> SEARCH_P
    User --> FILTER_P
    Agent --> VAL_P
    Agent --> REJ_P
    Admin --> VAL_P
    Admin --> REJ_P
    Admin --> DEL_P

    ADD_P -.->|include| AUTH
    VAL_P -.->|include| AUTH
    VIEW_P -.->|include| AUTH
```

### 7.2 Refined Use Case — Property Management (Owner)

```mermaid
graph LR
    Owner(["👤 Property Owner"])

    subgraph PropMgmt["Property Management"]
        ADD([Add Property])
        MOD([Modify Property])
        DEL([Delete Property])
        VIEW([View My Properties])
        IMG([Upload Images])
        AUTH([authenticate])
    end

    Owner --> ADD
    Owner --> MOD
    Owner --> DEL
    Owner --> VIEW
    ADD -.->|include| IMG
    ADD -.->|include| AUTH
    MOD -.->|include| AUTH
    DEL -.->|include| AUTH
    MOD -.->|extend| VIEW
    DEL -.->|extend| VIEW
```

### 7.3 Refined Use Case — Property Validation (Agent/Admin)

```mermaid
graph LR
    Agent(["👤 Real Estate Agent"])
    Admin(["👤 Administrator"])

    subgraph Validation["Property Validation"]
        LIST_PEND([List Pending Properties])
        APPROVE([Approve Property])
        REJECT([Reject Property])
        AUTH([authenticate])
    end

    Agent --> LIST_PEND
    Agent --> APPROVE
    Agent --> REJECT
    Admin --> LIST_PEND
    Admin --> APPROVE
    Admin --> REJECT
    APPROVE -.->|include| LIST_PEND
    REJECT -.->|include| LIST_PEND
    LIST_PEND -.->|include| AUTH
```

---

## 8. Sprint 2 — Sequence Diagrams

### 8.1 Add Property Sequence Diagram

```mermaid
sequenceDiagram
    actor Owner as Property Owner
    participant Frontend
    participant Proxy as api-proxy.js
    participant ZohoCreator as Zoho Creator\n(Property Form)

    Owner->>Frontend: Fill property form (title, price, location, type)
    Owner->>Frontend: Upload images
    Frontend->>Proxy: POST /api/properties {formData + images}
    Proxy->>Proxy: Build property payload\nbuildPropertyLocationPayload()
    Proxy->>ZohoCreator: POST /form/Property/record\n{data: {..., Validation_Status: "pending"}}
    ZohoCreator-->>Proxy: {code: 3000, data: {ID, ID1}}
    Proxy->>Proxy: Upload images to property record
    Proxy-->>Frontend: {success: true, propertyId}
    Frontend-->>Owner: "Property submitted for validation"
```

### 8.2 Validate Property Sequence Diagram

```mermaid
sequenceDiagram
    actor Agent as Agent / Admin
    participant Frontend
    participant Proxy as api-proxy.js
    participant ZohoCreator as Zoho Creator

    Agent->>Frontend: View pending properties list
    Frontend->>Proxy: GET /api/properties/pending
    Proxy->>ZohoCreator: GET /report/All_Properties\n?criteria=(Validation_Status=="pending")
    ZohoCreator-->>Proxy: List of pending properties
    Proxy-->>Frontend: Pending properties

    Agent->>Frontend: Click "Approve" on property [ID]
    Frontend->>Proxy: PUT /api/properties/{id}/validate {status: "approved"}
    Proxy->>Proxy: updatePropertyValidationStatusDirect(id, "approved")
    Proxy->>ZohoCreator: PATCH /report/All_Properties/{id}\n{Validation_Status: "approved"}
    ZohoCreator-->>Proxy: 200 OK
    Proxy->>Proxy: clearPropertiesResponseCache()
    Proxy-->>Frontend: {success: true}
    Frontend-->>Agent: Property approved & visible on platform
```

### 8.3 Search Property Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Proxy as api-proxy.js
    participant Cache as In-Memory Cache
    participant ZohoCreator as Zoho Creator

    User->>Frontend: Enter search keyword / location
    Frontend->>Proxy: GET /api/properties?search=keyword
    Proxy->>Cache: Check propertiesResponseCache (TTL=15s)
    alt Cache Hit
        Cache-->>Proxy: Cached properties list
    else Cache Miss
        Proxy->>ZohoCreator: GET /report/All_Properties\n?criteria=(Validation_Status=="approved")
        ZohoCreator-->>Proxy: All approved properties
        Proxy->>Cache: Store in cache
    end
    Proxy->>Proxy: Filter by keyword/location/price/type
    Proxy-->>Frontend: Filtered properties
    Frontend-->>User: Display matching property cards
```

---

## 9. Sprint 2 — Class Diagram

```mermaid
classDiagram
    class User {
        +id : int
        +name : string
        +email : string
        +role : string
    }

    class PropertyOwner {
        +addProperty()
        +updateProperty(propertyId)
        +deleteProperty(propertyId)
    }

    class Property {
        +id : int
        +title : string
        +description : string
        +location : string
        +price : float
        +type : string
        +status : string
        +validationStatus : string
        +addImage()
        +updateAvailability()
    }

    class RealEstateAgent {
        +validateProperty(propertyId)
    }

    class Administrator {
        +deleteProperty(propertyId)
    }

    User <|-- PropertyOwner
    User <|-- RealEstateAgent
    User <|-- Administrator
    PropertyOwner "1" --> "0..*" Property : owns
    RealEstateAgent ..> Property : validates
    Administrator ..> Property : manages
```

---

## 10. Sprint 3 — Use Case Diagrams

### 10.1 General Use Case Diagram — Sprint 3

```mermaid
graph LR
    Tenant(["👤 Tenant"])
    Buyer(["👤 Buyer"])
    Owner(["👤 Property Owner"])
    Admin(["👤 Administrator"])

    subgraph Sprint3["Sprint 3 — Reservations, Purchases, Contracts & Payments"]
        CREATE_R([Create Reservation])
        VIEW_R([View Reservations])
        CANCEL_R([Cancel Reservation])
        CONFIRM_R([Confirm Reservation])
        SUBMIT_P([Submit Purchase Request])
        TRACK_P([Track Purchase Status])
        ACCEPT_R([Accept Reservation])
        REJECT_R([Reject Reservation])
        GEN_C([Generate Contract])
        VIEW_C([Consult Contracts])
        TRACK_PAY([Track Payments])
        AUTH([authenticate])
    end

    Tenant --> CREATE_R
    Tenant --> VIEW_R
    Tenant --> CANCEL_R
    Tenant --> CONFIRM_R
    Buyer --> SUBMIT_P
    Buyer --> TRACK_P
    Buyer --> VIEW_C
    Owner --> ACCEPT_R
    Owner --> REJECT_R
    Owner --> VIEW_C
    Admin --> GEN_C
    Admin --> VIEW_C
    Admin --> TRACK_PAY

    CREATE_R -.->|include| AUTH
    SUBMIT_P -.->|include| AUTH
    GEN_C -.->|include| CONFIRM_R
    GEN_C -.->|include| SUBMIT_P
```

### 10.2 Refined Use Case — Reservation Management

```mermaid
graph LR
    Tenant(["👤 Tenant"])
    Owner(["👤 Property Owner"])

    subgraph ResMgmt["Reservation Management"]
        CREATE([Create Reservation])
        CONFIRM([Confirm Reservation])
        VIEW([View Reservations])
        CANCEL([Cancel Reservation])
        ACCEPT([Accept Reservation])
        REJECT([Reject Reservation])
        CHECK([Check Availability])
        CALC([Calculate Price])
    end

    Tenant --> CREATE
    Tenant --> CONFIRM
    Tenant --> VIEW
    Tenant --> CANCEL
    Owner --> ACCEPT
    Owner --> REJECT
    Owner --> VIEW

    CREATE -.->|include| CHECK
    CONFIRM -.->|include| CALC
    ACCEPT -.->|extend| CONFIRM
```

### 10.3 Refined Use Case — Transaction Management

```mermaid
graph LR
    Buyer(["👤 Buyer"])
    Admin(["👤 Administrator"])

    subgraph Trans["Transaction Management"]
        SUBMIT([Submit Purchase Request])
        TRACK([Track Purchase Status])
        VIEW_C([Consult Contracts])
        DEL_C([Delete Contract])
        TRACK_PAY([Track Payments])
        MAKE_PAY([Make Payment])
    end

    Buyer --> SUBMIT
    Buyer --> TRACK
    Buyer --> VIEW_C
    Buyer --> MAKE_PAY
    Admin --> VIEW_C
    Admin --> DEL_C
    Admin --> TRACK_PAY

    SUBMIT -.->|include| TRACK
    MAKE_PAY -.->|include| VIEW_C
```

---

## 11. Sprint 3 — Sequence Diagrams

### 11.1 Create Reservation Sequence Diagram

```mermaid
sequenceDiagram
    actor Tenant
    participant Frontend
    participant Proxy as api-proxy.js
    participant ZohoWF as Zoho Creator\nWorkflows
    participant ZohoCreator as Zoho Creator\n(Reservation Form)

    Tenant->>Frontend: Select property & dates
    Frontend->>Proxy: POST /api/reservations/check\n{propertyId, startDate, endDate}
    Proxy->>ZohoWF: Trigger "Check_Property_Availability" workflow
    ZohoWF-->>Proxy: {available: true/false}
    alt Property Available
        Proxy-->>Frontend: Property is available
        Tenant->>Frontend: Confirm reservation
        Frontend->>Proxy: POST /api/reservations\n{propertyId, startDate, endDate}
        Proxy->>Proxy: convertDateToZoho(startDate, endDate)
        Proxy->>ZohoCreator: POST /form/Reservation/record\n{User, Property, Start_Date, End_Date}
        ZohoCreator->>ZohoWF: Trigger "status&calcul" workflow
        ZohoWF-->>ZohoCreator: Set status="pending", total_price calculated
        ZohoCreator-->>Proxy: {code: 3000, data: {ID}}
        Proxy-->>Frontend: Reservation created
        Frontend-->>Tenant: "Reservation submitted successfully"
    else Property Not Available
        Proxy-->>Frontend: "Property not available for selected dates"
        Frontend-->>Tenant: Show error message
    end
```

### 11.2 Generate Contract Sequence Diagram

```mermaid
sequenceDiagram
    actor Owner as Property Owner
    participant ZohoCreator as Zoho Creator
    participant ContractWF as Contract\nGeneration Workflow
    participant PaymentWF as Payment\nGeneration Workflow

    Owner->>ZohoCreator: Accept Reservation (status → "confirmed")
    ZohoCreator->>ContractWF: Trigger Contract workflow
    ContractWF->>ZohoCreator: Create Contract record\n{type: "rental", Reservation: ID, status: "active"}
    ZohoCreator->>PaymentWF: Trigger Payment workflow
    PaymentWF->>ZohoCreator: Create Payment record\n{amount: totalPrice, status: "pending"}
    ZohoCreator-->>Owner: Contract & Payment generated
```

### 11.3 Submit Purchase Sequence Diagram

```mermaid
sequenceDiagram
    actor Buyer
    participant Frontend
    participant Proxy as api-proxy.js
    participant ZohoCreator as Zoho Creator\n(Purchase Form)
    participant AutoSetWF as "auto_set_fields"\nDeluge Workflow

    Buyer->>Frontend: Click "Submit Purchase Request"
    Frontend->>Proxy: POST /api/purchases {propertyId}
    Proxy->>ZohoCreator: POST /form/Purchase/record\n{Buyer: userId, Property: propertyId}
    ZohoCreator->>AutoSetWF: Trigger auto_set_fields workflow
    AutoSetWF->>ZohoCreator: Set status="pending",\nrequestDate=today, seller=propertyOwner
    ZohoCreator-->>Proxy: {code: 3000, data: {ID}}
    Proxy-->>Frontend: Purchase request created
    Frontend-->>Buyer: "Purchase request submitted"
```

---

## 12. Sprint 3 — Class Diagram

```mermaid
classDiagram
    class User {
        +id : int
        +email : string
        +role : string
    }

    class Property {
        +id : int
        +title : string
        +price : float
        +type : string
        +status : string
    }

    class Reservation {
        +id : int
        +startDate : date
        +endDate : date
        +status : string
        +totalPrice : float
        +calculateTotalPrice()
        +changeStatus(newStatus)
    }

    class Purchase {
        +id : int
        +requestDate : date
        +status : string
        +updateStatus(newStatus)
    }

    class Contract {
        +id : int
        +type : string
        +creationDate : date
        +status : string
        +generatePDF()
        +activateContract()
    }

    class Payment {
        +id : int
        +amount : float
        +paymentDate : date
        +status : string
        +validatePayment()
    }

    User "1" --> "0..*" Reservation : creates
    User "1" --> "0..*" Purchase : makes
    Property "1" --> "0..*" Reservation : subject of
    Property "1" --> "0..*" Purchase : subject of
    Reservation "1" --> "0..1" Contract : generates
    Purchase "1" --> "0..1" Contract : generates
    Contract "1" --> "1" Payment : includes
```

---

## 13. Sprint 4 — Use Case Diagrams

### 13.1 General Use Case Diagram — Sprint 4

```mermaid
graph LR
    User(["👤 User\n(Tenant/Buyer)"])
    Owner(["👤 Property Owner"])
    Agent(["👤 Real Estate Agent"])
    Admin(["👤 Administrator"])
    Bot(["🤖 AI Chatbot\n(Groq/LLaMA)"])

    subgraph Sprint4["Sprint 4 — AI Chatbot & Dashboard"]
        CHAT_USER([Ask chatbot\nabout properties])
        CHAT_RES([Retrieve\nreservation status])
        CHAT_PUR([Retrieve\npurchase status])
        CHAT_OWNER([Get property\ninsights])
        LIST_USERS([List all users])
        LIST_PEND([List pending\nproperties])
        APPROVE([Approve property\nvia chatbot])
        REJECT([Reject property\nvia chatbot])
        DEL_USER([Delete user\nvia chatbot])
        DEL_PROP([Delete property\nvia chatbot])
        SHOW_CHART([Show Analytics\nDashboard])
        AUTH([authenticate])
    end

    User --> CHAT_USER
    User --> CHAT_RES
    User --> CHAT_PUR
    Owner --> CHAT_OWNER
    Agent --> LIST_PEND
    Agent --> APPROVE
    Agent --> REJECT
    Admin --> LIST_USERS
    Admin --> LIST_PEND
    Admin --> APPROVE
    Admin --> REJECT
    Admin --> DEL_USER
    Admin --> DEL_PROP
    Admin --> SHOW_CHART

    Bot ..> CHAT_USER : processes
    Bot ..> LIST_USERS : executes
    Bot ..> APPROVE : executes

    CHAT_USER -.->|include| AUTH
    LIST_USERS -.->|include| AUTH
```

### 13.2 Refined Use Case — Chatbot Interaction

```mermaid
graph LR
    User(["👤 User"])
    Admin(["👤 Administrator"])
    Agent(["👤 Agent"])

    subgraph ChatUC["Chatbot Interaction"]
        SEND([Send Message])
        GET_PROP([Query Properties])
        GET_RES([Query Reservations])
        GET_PUR([Query Purchases])
        GET_PAY([Query Payments])
        EXEC_ACT([Execute Action])
        SHOW_DASH([Show Dashboard])
    end

    User --> SEND
    Admin --> SEND
    Agent --> SEND

    SEND -.->|include| GET_PROP
    SEND -.->|extend| GET_RES
    SEND -.->|extend| GET_PUR
    SEND -.->|extend| GET_PAY
    SEND -.->|extend| EXEC_ACT
    EXEC_ACT -.->|extend| SHOW_DASH
```

### 13.3 Refined Use Case — Admin Chatbot Supervision

```mermaid
graph LR
    Admin(["👤 Administrator"])

    subgraph AdminChat["Admin Chatbot Supervision"]
        LIST_U([LIST_USERS action])
        DEL_U([DELETE_USER action])
        LIST_P([LIST_PENDING action])
        APP_P([APPROVE_PROP action])
        REJ_P([REJECT_PROP action])
        DEL_P([DELETE_PROP action])
        CHART([SHOW_CHART action])
    end

    Admin --> LIST_U
    Admin --> DEL_U
    Admin --> LIST_P
    Admin --> APP_P
    Admin --> REJ_P
    Admin --> DEL_P
    Admin --> CHART

    APP_P -.->|include| LIST_P
    REJ_P -.->|include| LIST_P
    DEL_U -.->|include| LIST_U
```

---

## 14. Sprint 4 — Sequence Diagrams

### 14.1 Chatbot Interaction Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Proxy as api-proxy.js\n/chat endpoint
    participant ZohoCreator as Zoho Creator\n(Data Context)
    participant Groq as Groq API\n(LLaMA 3.1 8B)

    User->>Frontend: Type message in chatbot UI
    Frontend->>Proxy: POST /chat {message, conversationHistory}

    Proxy->>Proxy: Identify user role\n(isAdmin / isAgent / isOwner / isUser)
    Proxy->>ZohoCreator: Fetch contextual data\n(properties, reservations, purchases...)
    ZohoCreator-->>Proxy: Role-scoped data

    Proxy->>Proxy: Build system prompt\nwith role + real-time context
    Proxy->>Groq: POST /openai/v1/chat/completions\n{model: llama-3.1-8b-instant,\nmessages: [system+history+user]}
    Groq-->>Proxy: AI response (may contain [ACTION:XXX:param])

    alt Response contains [ACTION:XXX] (admin/agent only)
        Proxy->>Proxy: Detect & extract action tag
        Proxy->>ZohoCreator: Execute action via Zoho API
        ZohoCreator-->>Proxy: Action result
        Proxy->>Proxy: Append result to reply\nRemove action tags from text
    end

    Proxy-->>Frontend: {reply: "...", chart?: {url, title}}
    Frontend-->>User: Display chatbot response\n(+ optional analytics chart)
```

### 14.2 Admin Chatbot Action — Approve Property

```mermaid
sequenceDiagram
    actor Admin
    participant Frontend
    participant Proxy as api-proxy.js
    participant Groq as Groq API
    participant ZohoCreator as Zoho Creator

    Admin->>Frontend: "show me pending properties"
    Frontend->>Proxy: POST /chat {message: "show me pending properties"}
    Proxy->>ZohoCreator: GET /report/All_Properties\n?criteria=(Validation_Status=="pending")
    ZohoCreator-->>Proxy: Pending properties list
    Proxy->>Groq: Request with properties context
    Groq-->>Proxy: Reply + [ACTION:LIST_PENDING]
    Proxy->>Proxy: Execute LIST_PENDING action
    Proxy-->>Frontend: List of pending properties with IDs
    Frontend-->>Admin: Display pending properties

    Admin->>Frontend: "validate property [ID: 42]"
    Frontend->>Proxy: POST /chat {message: "validate property 42"}
    Proxy->>Groq: Classify action
    Groq-->>Proxy: [ACTION:APPROVE_PROP:42]
    Proxy->>Proxy: updatePropertyValidationStatusDirect("42", "approved")
    Proxy->>ZohoCreator: PATCH Validation_Status → "approved"
    ZohoCreator-->>Proxy: 200 OK
    Proxy->>Proxy: clearPropertiesResponseCache()
    Proxy-->>Frontend: "Property [42] approved successfully"
    Frontend-->>Admin: Confirmation message
```

### 14.3 Show Analytics Dashboard Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Frontend
    participant Proxy as api-proxy.js
    participant Groq as Groq API
    participant Analytics as Zoho Analytics\nDashboard

    Admin->>Frontend: "show me the dashboard"
    Frontend->>Proxy: POST /chat {message: "show me the dashboard"}
    Proxy->>Groq: Request with admin context
    Groq-->>Proxy: [ACTION:SHOW_CHART:dashboard]
    Proxy->>Proxy: Resolve ANALYTICS_DASHBOARD_URL\nfrom environment config
    Proxy-->>Frontend: {reply: "Here is your dashboard", chart: {url, title}}
    Frontend->>Analytics: Embed Zoho Analytics iframe
    Analytics-->>Frontend: KPI charts (properties, users,\nreservations, contracts)
    Frontend-->>Admin: Interactive analytics dashboard
```

---

## 15. Sprint 4 — Final Global Class Diagram

> This is the complete class diagram covering all entities across all sprints.

```mermaid
classDiagram
    class User {
        +id : int
        +name : string
        +email : string
        +password : string
        +phone : string
        +role : string
        +register()
        +login()
        +logout()
        +resetPassword()
        +viewAllProperties()
        +searchPropertyByLocation(location)
        +searchPropertyByPrice(min, max)
        +filterPropertyByType(type)
        +updateProfile()
    }

    class Tenant {
        +createReservationRequest(property, startDate, endDate)
        +confirmReservation(reservationId)
        +viewMyReservations()
        +cancelReservation(reservationId)
    }

    class Buyer {
        +submitPurchaseRequest(propertyId)
        +trackPurchaseStatus(purchaseId)
    }

    class PropertyOwner {
        +addProperty(title, price, location, description)
        +updateProperty(propertyId)
        +deleteProperty(propertyId)
        +viewPropertyReservations(propertyId)
        +acceptReservation(reservationId)
        +rejectReservation(reservationId)
    }

    class RealEstateAgent {
        +validateProperty(propertyId)
        +assistReservationProcess(reservationId)
        +assistPurchaseProcess(purchaseId)
    }

    class Administrator {
        +viewUsers()
        +updateUserRole(userId, role)
        +deleteUser(userId)
        +generateContract(reservationId)
        +recordPayment(contractId, amount)
        +trackPayment(paymentId)
        +viewDashboardKPIs()
        +receiveAlerts()
    }

    class AIChatbot {
        +model : string
        +groqApiKey : string
        +answerPropertyQuery()
        +retrieveReservationStatus(userId)
        +retrievePurchaseStatus(userId)
        +providePropertyInsights(ownerId)
        +executeAction(action, param)
        +buildContextPrompt(role, data)
    }

    class Property {
        +id : int
        +title : string
        +description : string
        +location : string
        +price : float
        +type : string
        +status : string
        +validationStatus : string
        +addImage()
        +updateAvailability()
    }

    class Reservation {
        +id : int
        +startDate : date
        +endDate : date
        +status : string
        +totalPrice : float
        +calculateTotalPrice()
        +changeStatus(newStatus)
    }

    class Purchase {
        +id : int
        +requestDate : date
        +status : string
        +seller : string
        +updateStatus(newStatus)
    }

    class Contract {
        +id : int
        +type : string
        +creationDate : date
        +status : string
        +generatePDF()
        +activateContract()
    }

    class Payment {
        +id : int
        +amount : float
        +paymentDate : date
        +status : string
        +validatePayment()
    }

    %% Inheritance
    User <|-- Tenant
    User <|-- Buyer
    User <|-- PropertyOwner
    User <|-- RealEstateAgent
    User <|-- Administrator

    %% Associations
    AIChatbot ..> User : assists

    Tenant "1" --> "0..*" Reservation : creates
    Reservation "0..*" --> "1" Property : concerns
    Reservation "1" --> "0..1" Contract : generates

    Buyer "1" --> "0..*" Purchase : makes
    Purchase "0..*" --> "1" Property : isPurchasedBy
    Purchase "1" --> "0..1" Contract : generates

    Contract "1" --> "1" Payment : includes

    PropertyOwner "1" --> "0..*" Property : owns

    Administrator ..> User : manages
    Administrator ..> Contract : manages
    Administrator ..> Payment : tracks

    RealEstateAgent ..> Property : validates
    RealEstateAgent ..> Reservation : assists
    RealEstateAgent ..> Purchase : assists
```

---

## Quick Export Guide

| Tool | How to use |
|------|-----------|
| **mermaid.live** | Copy any diagram block → paste at mermaid.live → export PNG/SVG |
| **VS Code** | Install "Mermaid Preview" extension → preview inline |
| **draw.io** | Extras → Edit Diagram → paste Mermaid code |
| **GitHub / GitLab** | Supported natively in Markdown files |
| **Notion** | `/code` block → select Mermaid language |

> **Tip:** For your Word report, export each diagram as **PNG at 300 DPI** from mermaid.live, then insert into the placeholders marked in red in `PFE_Report_RealEstate_NEXFLOW.docx`.
