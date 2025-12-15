# Nexus Platform

![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?style=flat&logo=go)
![Microservices](https://img.shields.io/badge/Architecture-Microservices-orange)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

**Nexus Platform** is a high-performance, scalable cryptocurrency exchange backend solution. It is designed to handle high concurrency, ensure fund safety through double-entry bookkeeping, and synchronize blockchain data in real-time.

> **Note:** This project demonstrates a production-ready architecture for Web3 CEX (Centralized Exchange).

## 🏗 Architecture

The system follows the **Monorepo** pattern and adopts **Go-Zero** as the microservice framework.

### Core Services
- **User Service**: Handles authentication (JWT), KYC, and user profile management.
- **Asset Service**: The core ledger system. Implements **TCC (Try-Confirm-Cancel)** distributed transactions and optimistic locking to prevent double-spending.
- **Order Service**: High-throughput order processing system with persistent message queues.
- **Chain Indexer**: (In Progress) Real-time blockchain data synchronization mechanism supporting Ethereum (EVM).

## 🛠 Tech Stack

- **Language**: Golang (1.24+)
- **Framework**: Go-Zero (gRPC + HTTP)
- **Database**: MySQL 8.0 (Sharding ready)
- **Cache**: Redis Cluster (Lua scripts for atomicity)
- **Message Queue**: RocketMQ / Kafka (Traffic shaving)
- **Service Discovery**: Etcd
- **Infrastructure**: Docker, Kubernetes

## 🚀 Quick Start

### Prerequisites
- Go 1.24+
- Docker & Docker Compose
- Goctl (Go-Zero tools)

### Installation

```bash
# Clone the repo
git clone [https://github.com/zy99978455-otw/nexus-platform.git](https://github.com/zy99978455-otw/nexus-platform.git)

# Install dependencies
go mod tidy

# Start infrastructure (MySQL, Redis, Etcd)
cd deploy
docker-compose up -d