# OSPF Configuration on Three Routers Using Cisco Packet Tracer (Linear Topology)

## 📘 Project Overview
This project demonstrates the configuration of **OSPF (Open Shortest Path First)** on **three Cisco 2811 routers** arranged in a **linear (chain) topology** using Cisco Packet Tracer.

The lab starts from a blank workspace and covers hardware setup, IP addressing, OSPF configuration, and end-to-end verification. All routers participate in **OSPF Area 0**, enabling dynamic route exchange between multiple LANs.

---

## 🎯 Project Objectives
- Build a linear WAN topology using serial links
- Configure LAN and WAN interfaces
- Implement **OSPF dynamic routing**
- Understand OSPF Area 0 operation
- Verify routing table and end-to-end connectivity

---

## 🧱 Network Topology

### Topology Type
**Linear / Chain Topology**


Router0 ↔ Router1 ↔ Router2


---

### Devices Used
- **3 × Cisco 2811 Routers**
- **3 × Cisco 2960 Switches**
- **3 × PCs**
- **Serial WAN links**

---

## ⚙️ Hardware Preparation

### Serial Module Installation
Cisco 2811 routers do not include serial ports by default.

For **each router**:
- Power OFF the router
- Install **WIC-2T module**
- Power ON the router

This enables serial WAN connectivity between routers.

---

## 🌐 IP Addressing Scheme

### LAN Networks
| Router | LAN Network | Gateway |
|------|------------|---------|
| Router0 | 192.168.10.0/24 | 192.168.10.1 |
| Router1 | 192.168.20.0/24 | 192.168.20.1 |
| Router2 | 192.168.30.0/24 | 192.168.30.1 |

---

### WAN Networks
| Link | Network |
|----|---------|
| R0 ↔ R1 | 10.1.1.0/30 |
| R1 ↔ R2 | 10.2.2.0/30 |

---

## 🔁 Routing Protocol

### OSPF Configuration
- **Routing Protocol**: OSPF
- **Process ID**: 1
- **Area**: 0 (Backbone Area)

Wildcard masks are used to define participating networks.

router ospf 1
network 192.168.X.0 0.0.0.255 area 0
network 10.X.X.0 0.0.0.3 area 0

---

## 🖥️ PC Configuration

| PC | IP Address | Subnet Mask | Default Gateway |
|----|-----------|-------------|-----------------|
| PC0 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |
| PC2 | 192.168.30.2 | 255.255.255.0 | 192.168.30.1 |

---

## ✅ Verification & Testing

### OSPF Route Verification
On Router0:
show ip route

Expected Result:
- Routes marked with **O** (OSPF)
- Networks `192.168.20.0` and `192.168.30.0` visible

---

### Connectivity Test
- PC0 → PC2 ✔  
- End-to-end communication confirmed across the network

OSPF convergence may take **~30 seconds**.

---

## 📂 Files Included
- `OSPF on 3 Routers.pkt`
- `README.md`

---

## 🧠 Key Learning Outcomes
- Linear WAN topology design
- OSPF configuration and verification
- Serial interface setup
- Wildcard mask usage
- Dynamic routing fundamentals

---

## 🛠 Tools Used
- Cisco Packet Tracer
- Cisco 2811 Routers
- Cisco 2960 Switches
- OSPF Routing Protocol

---

## 👤 Author
**Umar Farooq**  
Networking Lab Assignment

Example:

