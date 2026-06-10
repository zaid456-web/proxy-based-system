# Just InTime – Resilient Proxy-Based Testing Platform

## Overview

Just InTime is an AI-powered reliability platform that combines intelligent proxy routing, automated monitoring, and business logic validation to ensure both infrastructure reliability and application correctness.

Unlike traditional monitoring systems that only verify service availability, Just InTime validates whether the application is functioning according to defined business requirements while maintaining high availability through automated failover mechanisms.

---

## Key Features

### Intelligent Proxy Routing

* Intercepts incoming requests and routes them to backend services.
* Detects server failures, timeouts, and 5xx errors.
* Automatically redirects traffic to backup environments.
* Minimizes downtime and improves user experience.

### Autonomous Monitoring Agent

* Continuously monitors system health and error rates.
* Detects abnormal behavior in real time.
* Activates an automated kill-switch mechanism when predefined thresholds are exceeded.
* Helps maintain platform stability without manual intervention.

### AI-Powered Business Logic Validation

* Converts plain-English requirements into validation workflows.
* Uses Google Gemini to compare code behavior against expected business requirements.
* Generates automated PASS/FAIL results.
* Ensures software correctness beyond simple status-code checks.

### Workflow Automation

* Integrates with n8n for automated orchestration.
* Supports webhooks and event-driven validation.
* Enables rapid testing and deployment verification.

---

## System Architecture

### Infrastructure Reliability Layer

* Intelligent Proxy
* Request Routing Engine
* Automatic Failover Mechanism
* Monitoring Agent
* Kill-Switch Controller

### Business Logic Reliability Layer

* Requirement Management Dashboard
* n8n Automation Workflows
* Gemini Validation Engine
* Result Reporting System

---

## Tech Stack

### Frontend

* React 19
* Tailwind CSS v4
* Vite

### Backend

* Node.js
* Express.js
* Axios

### AI & Automation

* Google Gemini API
* n8n
* Webhooks

### Microservices

* Node.js-based services
* Payment Service Example

---

## Installation

### Prerequisites

* Node.js v18+
* n8n
* Google Gemini API Key

### Clone Repository

```bash
git clone <repository-url>
cd ProxyServer
npm install
```

### Install Dependencies

```bash
cd "Just InTime"
npm install

cd ../req-backend
npm install

cd ../payment_service
npm install
```

---

## Running the Application

### Start Proxy Server

```bash
node server.js
```

### Start Monitoring Agent

```bash
node agent.js
```

### Start Dashboard

```bash
cd "Just InTime"
npm run dev
```

### Start Automation Backend

```bash
cd req-backend
node server.js
```

### Start n8n

```bash
npx n8n start --tunnel
```

---

## Project Highlights

* Zero-downtime failover architecture
* AI-driven business logic validation
* Autonomous monitoring and recovery
* Automated workflow orchestration
* Real-time reliability tracking
* Full-stack dashboard implementation

---

## Future Enhancements

* Multi-region deployment support
* Kubernetes integration
* Advanced anomaly detection
* Predictive failure analysis
* Multi-model AI validation engine

---

## License

This project was developed for learning, innovation, and experimentation in resilient system design, AI-powered testing, and automation engineering.
