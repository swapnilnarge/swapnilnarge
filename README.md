<div align="center">

# 🧭 8-Month Dual Engineering Roadmap
### Data Structures & Algorithms · Backend Architecture · OS & Networking

![Timeline](https://img.shields.io/badge/Timeline-Sept_2026_–_May_2027-161B22?style=for-the-badge&logo=calendar&logoColor=58A6FF)
![Current Phase](https://img.shields.io/badge/Active_Focus-Phase_2:_Recursion_&_Spring_Boot-161B22?style=for-the-badge&logo=springboot&logoColor=6DB33F)
![Language](https://img.shields.io/badge/Primary_Stack-Java_21_(LTS)_/_PostgreSQL-161B22?style=for-the-badge&logo=openjdk&logoColor=ED8B00)

</div>

> [!IMPORTANT]
> **Daily Execution Cadence (2–3 Hours/Day)**
> - **DSA Block (60–90 min):** Pattern recognition, dry runs on paper, and timed LeetCode implementation in Java.
> - **Backend & Systems Block (60–90 min):** Spring Boot architecture, database internals, OS/Networking fundamentals, and portfolio builds.
> - **Exam Buffer:** Scheduled pause from **Dec 16, 2026 – Jan 31, 2027** for Semester 1 university exams.

---

## 📊 Roadmap Progress & Proof-of-Work Map

| Phase | Window | Core Focus | Linked Portfolio Proof-of-Work | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Sept 20 – Oct 31, 2026 | Searching, Cyclic Sort, Strings, SOLID, LLD, SQL Indexing | [`core-java-learning`](https://github.com/swapnilnarge/core-java-learning) | 🟡 **~62% Done** *(Spillover cleanup)* |
| **Phase 2** | Nov 1 – Dec 15, 2026 | Recursion, Backtracking, Linked Lists, Spring Boot, JPA, ACID, TCP/Mutexes | [`vaultwire`](https://github.com/swapnilnarge/vaultwire) *(Double-Entry Ledger API)* | 🟢 **In Progress** |
| **Buffer** | Dec 16, 2026 – Jan 31, 2027 | Phase 2 Catch-Up & Semester 1 University Exams | Exam Revision & Stabilization | ⏸️ **Scheduled** |
| **Phase 3** | Feb 1 – Mar 31, 2027 | Stacks, Queues, HashMaps, Trees, JWT Security, Redis, `epoll` | Multi-Tenant RBAC Engine & Cache Proxy | ⚪ **Upcoming** |
| **Phase 4** | Apr 1 – May 31, 2027 | Heaps, Graphs, Blind 75, Kafka/RabbitMQ, Docker, HLD, Linux Isolation | Distributed Event-Driven Capstone | ⚪ **Upcoming** |

---

## Phase 1: Foundations & Core Logic (Sept 20 – Oct 31, 2026)

### 🔹 Track 1: DSA & Logic Building (Kunal Kushwaha)
- [x] **Weeks 1–2 (Sept 20 – Oct 4): Searching Algorithms**
  - [x] Linear Search (1D, 2D arrays, finding min/max)
  - [x] Binary Search (Order-Agnostic, Floor/Ceiling, Mountain Array)
  - [x] 2D Binary Search (Row-wise, Column-wise, and Strictly Sorted Matrix)
  - [x] *Target:* [LC #704 — Binary Search](https://leetcode.com/problems/binary-search/)
  - [x] *Target:* [LC #35 — Search Insert Position](https://leetcode.com/problems/search-insert-position/)
  - [x] *Target:* [LC #33 — Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
  - [x] *Target:* [LC #74 — Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/)
- [ ] **Weeks 3–4 (Oct 5 – Oct 18): Sorting & Cyclic Pattern**
  - [x] Bubble Sort, Selection Sort, and Insertion Sort mechanics
  - [x] Cyclic Sort pattern (numbers in range $[1, N]$)
  - [ ] Time & Space Complexity analysis ($O(1)$, $O(N)$, $O(N^2)$)
  - [x] *Target:* [LC #268 — Missing Number](https://leetcode.com/problems/missing-number/)
  - [x] *Target:* [LC #448 — Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/)
  - [x] *Target:* [LC #287 — Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)
- [ ] **Weeks 5–6 (Oct 19 – Oct 31): Strings & Bit Manipulation**
  - [x] String immutability & `StringBuilder` memory behavior
  - [x] Two Pointers on Strings & Palindrome logic
  - [ ] Bitwise operators, Bit masks, and XOR tricks
  - [x] *Target:* [LC #125 — Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
  - [ ] *Target:* [LC #136 — Single Number](https://leetcode.com/problems/single-number/)
  - [ ] *Target:* [LC #191 — Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)

### 🔸 Track 2: Backend Engineering & Low-Level Design (LLD)
- [ ] **Weeks 1–2 (Sept 20 – Oct 4): Clean Core Java & Unit Testing**
  - [x] Document and implement `Optional` and `ParallelStream`
  - [x] Refactor `BankAccount` using SOLID principles
  - [ ] Master JUnit 5: Parameterized tests, assertions, exception verification
  - [x] Maintain Git hygiene (Conventional Commits, remote upstream branches)
- [ ] **Weeks 3–4 (Oct 5 – Oct 18): Low-Level Design (LLD) Patterns**
  - [ ] Creational Patterns: Factory, Builder, Singleton
  - [ ] Behavioral Patterns: Strategy Pattern (interchangeable business rules)
  - [ ] Structural Patterns: Decorator, Adapter
  - [ ] Reading: *Refactoring.Guru* and *Head First Design Patterns*
- [ ] **Weeks 5–6 (Oct 19 – Oct 31): Relational Database Fundamentals**
  - [x] PostgreSQL / MySQL setup via CLI/Docker
  - [x] Schema design: DDL, DML, Constraints, Normalization (1NF to 3NF)
  - [ ] Complex Joins, Aggregations (`GROUP BY`, `HAVING`)
  - [x] Database Indexing: How B-Trees rely on Binary Search logic

---

## Phase 2: Recursion & Web APIs (Nov 1 – Dec 15, 2026)

### 🔹 Track 1: DSA & Logic Building
- [ ] **Weeks 7–9 (Nov 1 – Nov 21): Recursion Masterclass**
  - [x] Call stack mechanics, recurrence relations, and base cases
  - [ ] Array recursion & Divide-and-Conquer
  - [ ] Merge Sort (in-place vs auxiliary array) & Quick Sort partitioning
  - [ ] Subsets, Subsequences & Permutations (Include/Exclude pattern)
  - [ ] *Target:* [LC #50 — Pow(x, n)](https://leetcode.com/problems/powx-n/)
  - [ ] *Target:* [LC #78 — Subsets](https://leetcode.com/problems/subsets/)
  - [ ] *Target:* [LC #46 — Permutations](https://leetcode.com/problems/permutations/)
- [ ] **Weeks 10–12 (Nov 22 – Dec 15): Backtracking & Linked Lists**
  - [ ] Matrix navigation, Maze traversal, N-Queens constraints
  - [ ] Singly, Doubly, and Circular Linked Lists built from scratch
  - [ ] Fast & Slow Pointers pattern (Floyd's Cycle Finding)
  - [ ] *Target:* [LC #206 — Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
  - [ ] *Target:* [LC #141 — Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)
  - [ ] *Target:* [LC #21 — Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)
  - [ ] *Target:* [LC #19 — Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

### 🔸 Track 2: Backend Engineering & API Design
- [ ] **Weeks 7–9 (Nov 1 – Nov 21): Web Fundamentals & Spring Boot Core**
  - [x] HTTP/HTTPS protocols, methods (`GET`, `POST`, `PUT`, `DELETE`), status codes
  - [ ] Client-Server architecture & JSON serialization
  - [ ] Spring Boot setup, Inversion of Control (IoC), Dependency Injection (DI)
  - [ ] Layered Architecture: `@RestController` ➔ `@Service` ➔ `@Repository`
- [ ] **Weeks 10–12 (Nov 22 – Dec 15): Persistence & Integration Testing**
  - [ ] Spring Data JPA & Hibernate ORM
  - [ ] Entity mappings (`@Entity`, `@OneToMany`, `@ManyToOne`, `@JoinColumn`)
  - [ ] Transaction management (`@Transactional` ACID boundaries)
  - [ ] Integration testing with Mockito and MockMvc
  - [ ] API verification via Postman

### 🔹 Track 3: OS & Computer Networking
- [ ] **Weeks 7–9 (Nov 12 – Nov 21): Transport Layer & Call Stack Mechanics**
  - [x] **DNS Resolution:** How domain names resolve to IP addresses *(correlates with Client-Server requests)*
  - [x] **TCP vs. UDP:** 3-way handshake, packet ordering, and ACKs *(why REST APIs rely on TCP)*
  - [x] **TLS/HTTPS Handshake:** How public/private keys encrypt traffic *(correlates with HTTP/HTTPS protocols)*
  - [ ] **HTTP Keep-Alive:** Reusing open TCP sockets instead of reconnecting per request
  - [ ] **OS Call Stack Frames:** Thread stack memory layout *(correlates with Track 1 Recursion & `StackOverflowError`)*
  - [ ] *Stop Line:* Skip BGP routing, subnetting math, and Wireshark hex dumps
- [ ] **Weeks 10–12 (Nov 22 – Dec 15): Concurrency & Database Connection Pipes**
  - [ ] **OS Mutexes & Deadlocks:** Thread contention mechanics *(correlates with PostgreSQL row locks & `@Transactional` ACID boundaries)*
  - [ ] **Persistent TCP Connection Pooling:** How HikariCP keeps 10 sockets permanently open to PostgreSQL
  - [ ] **OS File Descriptors & Page Cache:** Why an open socket/DB connection is an OS file handle & how Linux caches disk blocks in RAM
  - [ ] *Stop Line:* Skip lock-free atomic CAS assembly instructions and NVMe hardware controllers

---

## ⏸️ Semester 1 Exam & Spillover Buffer (Dec 16, 2026 – Jan 31, 2027)

> [!NOTE]
> **Exam & Catch-Up Window**
> - **Dec 16 – Dec 31, 2026:** Spillover buffer for Phase 1/2 leftovers (Bit Manipulation, LLD Strategy Pattern, Backtracking, Linked Lists, or JPA/Transactions) before exam prep takes priority.
> - **Jan 1 – Jan 31, 2027:** Semester 1 university exams & recovery. Zero new roadmap topics scheduled.

---

## Phase 3: Hierarchical Structures & System Components (Feb 1 – Mar 31, 2027)

### 🔹 Track 1: DSA & Logic Building
- [ ] **Weeks 13–16 (Feb 1 – Feb 28): Stacks, Queues & HashMaps**
  - [ ] Custom Stack/Queue, Circular Buffer, and dynamic resizing
  - [ ] Monotonic Stack pattern
  - [ ] HashMap mechanics: Hashing, Buckets, Collision resolution
  - [ ] *Target:* [LC #20 — Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
  - [ ] *Target:* [LC #155 — Min Stack](https://leetcode.com/problems/min-stack/)
  - [ ] *Target:* [LC #1 — Two Sum](https://leetcode.com/problems/two-sum/)
  - [ ] *Target:* [LC #49 — Group Anagrams](https://leetcode.com/problems/group-anagrams/)
- [ ] **Weeks 17–20 (Mar 1 – Mar 31): Binary Trees & BSTs**
  - [ ] Tree Traversals: BFS (Level-Order via Queue), DFS (Pre/In/Post order)
  - [ ] Binary Search Tree properties, validation, and self-balancing AVL rotations
  - [ ] *Target:* [LC #102 — Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
  - [ ] *Target:* [LC #104 — Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
  - [ ] *Target:* [LC #226 — Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
  - [ ] *Target:* [LC #98 — Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)
  - [ ] *Target:* [LC #236 — Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

### 🔸 Track 2: Distributed Caching & Scalable Backend
- [ ] **Weeks 13–16 (Feb 1 – Feb 28): Security & Resilient API Design**
  - [ ] Spring Security with Stateless JWT Authentication & Authorization
  - [ ] Global Exception Handling using `@RestControllerAdvice`
  - [ ] Jakarta Bean Validation (`@Valid`, `@NotNull`)
  - [ ] Pagination and sorting for high-volume endpoints
- [ ] **Weeks 17–20 (Mar 1 – Mar 31): Caching & Performance**
  - [ ] In-memory caching with Redis
  - [ ] Caching strategies: Cache-Aside, Write-Through, Eviction policies (LRU Cache)
  - [ ] Connection pooling (HikariCP) and query optimization (`EXPLAIN ANALYZE`)
  - [ ] Horizontal vs. Vertical scaling, Load Balancers (L4 vs. L7)

### 🔹 Track 3: OS & Computer Networking
- [ ] **Weeks 13–16 (Feb 1 – Feb 28): Reverse Proxies & Process Isolation**
  - [ ] **Forward vs. Reverse Proxy:** How Nginx routes traffic and terminates SSL before hitting Spring Boot
  - [ ] **Layer 4 vs. Layer 7 Load Balancing:** Routing by TCP IP/Port vs. HTTP URL/Headers *(correlates with Stateless JWT Auth)*
  - [ ] **HTTP Mechanics:** Headers, Cookies, and CORS preflight requests
  - [ ] **OS Process Environment:** Isolating secrets (JWT signing keys, DB credentials) via environment variables
  - [ ] *Stop Line:* Skip custom Envoy/Istio service mesh filters
- [ ] **Weeks 17–20 (Mar 1 – Mar 31): I/O Multiplexing & High-Throughput Servers**
  - [ ] **Blocking vs. Non-Blocking I/O (`epoll`):** How Tomcat Poller threads watch 8,192 idle sockets using only 200 worker threads
  - [ ] **Serialization & Network RTT:** Text JSON vs. binary protocols (Redis RESP) & minimizing network round-trips *(correlates with Redis Caching)*
  - [ ] *Stop Line:* Skip kernel-bypass networking (DPDK) and custom TCP congestion control algorithms

---

## Phase 4: Distributed Systems & Production Capstone (Apr 1 – May 31, 2027)

### 🔹 Track 1: DSA & Logic Building
- [ ] **Weeks 21–24 (Apr 1 – Apr 30): Heaps & Graph Traversal**
  - [ ] Min/Max Heaps, Heapify algorithm, `PriorityQueue`
  - [ ] Graph representations: Adjacency Matrix vs. Adjacency List
  - [ ] Graph traversal: BFS and DFS on graphs, Cycle detection
  - [ ] *Target:* [LC #215 — Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)
  - [ ] *Target:* [LC #347 — Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
  - [ ] *Target:* [LC #200 — Number of Islands](https://leetcode.com/problems/number-of-islands/)
  - [ ] *Target:* [LC #133 — Clone Graph](https://leetcode.com/problems/clone-graph/)
- [ ] **Weeks 25–28 (May 1 – May 31): Pattern Consolidation**
  - [ ] Mixed revision using Blind 75 / NeetCode 150 subsets
  - [ ] 1 Medium problem daily under timed conditions (30 minutes)
  - [ ] Focus on rapid pattern recognition

### 🔸 Track 2: High-Level Design (HLD) & Capstone
- [ ] **Weeks 21–24 (Apr 1 – Apr 30): Asynchronous Systems & Docker**
  - [ ] Asynchronous task execution with `@Async` and thread pools
  - [ ] Message brokers: Event-driven architecture with Apache Kafka / RabbitMQ
  - [ ] Dockerizing Spring Boot, PostgreSQL, and Redis with Docker Compose
- [ ] **Weeks 25–28 (May 1 – May 31): High-Level System Design (HLD)**
  - [ ] Architectural case studies: URL Shortener (TinyURL), API Rate Limiter, Notification Engine
  - [ ] Core theory: CAP Theorem, Database Sharding, Read Replicas, Consistency Models
  - [ ] Deploy capstone project with Swagger/OpenAPI documentation and full test suite

### 🔹 Track 3: OS & Computer Networking
- [ ] **Weeks 21–24 (Apr 1 – Apr 30): Containers & Linux Kernel Isolation**
  - [ ] **Linux Namespaces:** Isolating Process IDs, networks, and filesystems *(correlates with Dockerizing Spring Boot & PostgreSQL)*
  - [ ] **Linux cgroups:** Limiting CPU and RAM allocation per container
  - [ ] **Container Networking:** Docker bridge networks, internal DNS (`spring-app` finding `postgres-db`), and port mapping
  - [ ] *Stop Line:* Skip Kubernetes CNI plugins and multi-cluster overlay networking
- [ ] **Weeks 25–28 (May 1 – May 31): Distributed Network Realities**
  - [ ] **Network Partitions & Timeouts:** Split-brain failures, retries, and exponential backoff with jitter *(correlates with CAP Theorem & HLD)*
  - [ ] **Real-Time Protocols:** WebSockets vs. Server-Sent Events (SSE) vs. Long Polling *(correlates with Notification Engine case study)*
  - [ ] **Clock Drift & NTP:** Why server clocks drift and why distributed databases cannot rely on physical timestamps
  - [ ] *Stop Line:* Core foundation complete—save Raft/Paxos consensus and storage engine internals for SDE-2+
