# yashu
Research paper 


# AEGIS: Anticipatory Engine for Geolocated Intervention Against Scams  
### Federated Graph Anomaly Detection (FGAD) – Integrated Architecture

AEGIS is a real-time fraud hotspot prediction and automated interdiction system that leverages  
spatio-temporal transformers, federated causal graphs, and privacy-preserving anomaly detection  
to identify ATM cash-out threats before they occur.

This document explains **how FGAD (Federated Graph Anomaly Detection via Disentangled Representation Learning)**  
is integrated into the AEGIS pipeline to overcome core system challenges such as:

- Cross-bank data silos  
- Missing cross-bank fraud connections  
- High false positives  
- Model drift  
- Strict privacy/compliance constraints  
- Real-time latency requirements (< 90 seconds)

---

# 🚀 System Overview

AEGIS ingests NCRP complaints and banking telemetry, converts them into graph structures,  
performs local anomaly detection using disentangled representations, shares privacy-safe  
pseudo-nodes through a federated learning loop, and executes real-time hotspot predictions.

---

# 📈 AEGIS + FGAD Implementation Flowchart (GitHub-Optimized)

                   +-------------------------------+
                   |  NCRP Complaints + Telemetry |
                   +-------------------------------+
                                 |
                                 v
                  Kafka Streams → PostGIS Storage
                                 |
                                 v
                    +---------------------------+
                    |   Local Graph Builder     |
                    |  (ATM Nodes + Geo-Time)   |
                    +---------------------------+
                                 |
                                 v
                 +---------------------------------------+
                 |    Local CVAE + GNN Model (Bank i)    |
                 |  Z → [ C = Intrinsic | S = Style ]     |
                 +---------------------------------------+
                                 |
                                 v
                    Contrastive Disentanglement (InfoNCE)
                                 |
                                 v
                 Local Hotspot/Anomaly Scoring (Bank i)
                                 |
                                 v
          +-----------------------------------------------+
          |     Pseudo-Node Generator (Privacy-Safe)      |
          | Select top S-outliers → Create C_shared nodes |
          +-----------------------------------------------+
                                 |
                                 v
       Encrypted Upload via PySyft → Intel SGX Protection
                                 |
                                 v
          +------------------------------------------------+
          |         Central Federated Aggregator           |
          | Merge pseudo-nodes → Build Shared Pool         |
          | Reconstruct global graph (simulated edges)     |
          | FedAvg → Global Model Update                   |
          +------------------------------------------------+
                                 |
                                 v
                  ↓ Global Model Broadcast to Banks ↓
                                 |
                                 v
       +---------------------------------------------------+
       |     Real-Time Hotspot Prediction (Local)          |
       | CST-Transformer + Intrinsic Feature C             |
       | Output: Top 3 ATMs + Probability + CI             |
       +---------------------------------------------------+
                                 |
                                 v
   LEA Alerts → NPCI Digital Cordon → React/Flutter Dashboards
                                 |
                                 v
                        Feedback from LEAs
                                 |
                                 v
                 Temporal.io Nightly Retraining Loop


# AEGIS — System Challenges and FGAD-Driven Resolutions

This document provides a clear, professional breakdown of the key limitations faced by AEGIS 
along with the corresponding solutions enabled by the Federated Graph Anomaly Detection (FGAD) framework.

---

## 🚧 1. Challenge: Cross-Bank Data Silos

### **Issue**
Banks cannot exchange raw transaction telemetry due to DPDP 2023, RBI mandates, and internal compliance rules.  
This isolates fraud insights within individual banks and weakens national-level hotspot prediction.

### **FGAD-Driven Resolution**
- Introduces **privacy-preserving pseudo-node sharing** using CVAE-generated latent vectors  
  → no PII, no raw data, fully compliant.
- Builds a **global shared node pool** to simulate missing cross-bank edges.
- Performs **Federated Averaging (FedAvg)** using encrypted model updates via PySyft.

### **Impact on AEGIS**
Banks collaboratively learn fraud patterns **without sharing sensitive data**, enabling unified national intelligence.

---

## 🚧 2. Challenge: Inconsistent Fraud Patterns Across Regions & Banks

### **Issue**
Fraud behaviour varies across:
- Rural vs. Metropolitan clusters  
- Different banks  
- Different ATM ecosystems  

This “style noise” reduces model generalization and increases false positives.

### **FGAD-Driven Resolution**
Disentangles node features into:
- **C (Intrinsic Fraud Signal)** — behaviour truly tied to fraud  
- **S (Style/Region Signal)** — local behavioural noise  

AEGIS uses **C only** for hotspot prediction.

### **Impact on AEGIS**
More stable, portable, and reliable predictions regardless of geography or bank-specific variations.

---

## 🚧 3. Challenge: Missing Links Between Banks (Incomplete Fraud Graph)

### **Issue**
Fraudsters frequently hop across banks:
SBI → HDFC → Paytm → Cash-out ATM  
But due to isolated bank datasets, AEGIS sees **no cross-bank relationships**, losing critical fraud chains.

### **FGAD-Driven Resolution**
- Identifies **S-outlier nodes** likely tied to other banks.
- Generates **pseudo-neighbors** to simulate inter-bank connectivity.
- Builds a **global adjacency matrix** combining local and simulated edges.

### **Impact on AEGIS**
Hidden multi-bank fraud pathways become visible, strengthening hotspot prediction and interdiction capability.

---

## 🚧 4. Challenge: Rapid Evolution of Criminal Tactics (Model Drift)

### **Issue**
Attackers evolve techniques quickly, making static models obsolete and reducing prediction accuracy.

### **FGAD-Driven Resolution**
- CVAE + contrastive learning increase robustness to **concept drift**.
- **Nightly federated retraining** incorporates:
  - LEA feedback  
  - Adversarial testing  
  - New complaint data  

### **Impact on AEGIS**
A self-updating prediction engine that adapts continuously to emerging scam patterns.

---

## 🚧 5. Challenge: High False Positives Reduce LEA Trust

### **Issue**
Excessive alerts → operational fatigue → reduced adoption by LEAs.

### **FGAD-Driven Resolution**
- Intrinsic features (C) improve anomaly boundaries.
- Cross-bank pseudo-neighbors provide stronger context.
- Generates **explainable anomaly reasoning** for transparency.

### **Impact on AEGIS**
LEAs receive **fewer, more accurate alerts**, improving confidence and operational trust.

---

## 🚧 6. Challenge: Real-Time Latency Constraints (< 90 Seconds)

### **Issue**
AEGIS must predict and trigger cordons *faster than fraudsters can reach an ATM*.

### **FGAD-Driven Resolution**
- Only the top **10% pseudo-nodes** are shared → extremely lightweight.
- **Local inference** ensures no cross-bank round trips.
- Global aggregation performed **nightly**, not during live operation.

### **Impact on AEGIS**
Consistently meets the <90-second requirement with high reliability.

---

## 🚧 7. Challenge: Institutional & Regulatory Friction

### **Issue**
Banks, LEAs, and NPCI require robust privacy, compliance, and audit controls to adopt AEGIS.

### **FGAD-Driven Resolution**
- CVAE ensures **zero raw-data exchange** across banks.
- Federated updates run inside **Intel SGX secure enclaves**.
- All shared-node activity logged immutably on **Hyperledger Fabric**.

### **Impact on AEGIS**
Provides strong compliance guarantees → faster onboarding, approvals, and pilot deployment.

---

## ✅ Summary

FGAD directly resolves AEGIS’s most critical constraints by enabling:
- Privacy-preserving collaboration  
- Accurate cross-bank fraud graph reconstruction  
- Robust, drift-resistant anomaly detection  
- Real-time hotspot prediction  
- Regulatory-compliant intelligence sharing  

This transforms AEGIS into a **nationwide, predictive, privacy-preserving fraud interdiction engine**.

