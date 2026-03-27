# 📊 PRD — Private Prediction Market (FHE-Powered)

## 🕶️ Product Name

**(Working Title)**: ShadowMarket

---

# 🧠 1. Overview

## 📌 Summary

ShadowMarket is a **privacy-preserving prediction market** that enables users to submit forecasts and stake funds **without revealing their positions publicly**.

Using Fully Homomorphic Encryption (FHE), all predictions and stake amounts remain encrypted throughout the lifecycle of the market, while outcomes and rewards are computed on-chain.

---

## 🎯 Vision

To become the foundational infrastructure for **confidential forecasting and market intelligence**, where users can express beliefs and allocate capital **without exposing strategy or influence**.

---

## 🚨 Problem Statement

Traditional prediction markets suffer from:

* **Strategy leakage** — users copy others’ predictions
* **Whale influence** — large players skew market perception
* **Front-running & manipulation**
* **Lack of privacy** for institutional participation

These issues reduce fairness and limit adoption.

---

## 💡 Solution

ShadowMarket introduces:

* 🔐 Encrypted predictions
* 💰 Hidden stake amounts
* ⚙️ On-chain computation over encrypted data
* 🔍 Selective result disclosure

This ensures:

> fair, unbiased, and manipulation-resistant prediction markets

---

# 🧩 2. Core Features

---

## 🧾 2.1 Market Creation

### Description

Users (or admin) can create prediction markets.

### Inputs:

* Market question (e.g., “Will ETH be above $5k by Dec?”)
* Market type (YES/NO for MVP)
* Deadline timestamp

### Output:

* Market ID
* Market stored on-chain

---

## 🔐 2.2 Encrypted Prediction Submission

### Description

Users submit predictions with encrypted values.

### Inputs (Client-side):

* Prediction (YES / NO)
* Stake amount

### Process:

* Data encrypted in frontend using FHE SDK
* Encrypted values sent to contract

### Output:

* Encrypted prediction stored on-chain

---

## 🧠 2.3 Encrypted Aggregation

### Description

The contract aggregates predictions without decrypting them.

### Operations:

* Sum total stakes
* Count predictions
* Prepare reward calculations

### Key Property:

> No individual prediction or stake is revealed

---

## 🏁 2.4 Market Resolution

### Description

After deadline, the market outcome is provided.

### Input:

* Actual result (YES / NO)

### Process:

* Contract compares encrypted predictions to result
* Determines winners using FHE operations

---

## 💸 2.5 Private Reward Distribution

### Description

Winners receive rewards without exposing amounts publicly.

### Process:

* Rewards computed on encrypted stakes
* Only users can decrypt their payout

---

## 🔍 2.6 Selective Disclosure (Optional / Future)

### Description

Users can choose to reveal:

* their prediction
* their earnings

For:

* audits
* proof of performance
* analytics

---

# 🔄 3. User Flow

---

## 👤 User Journey

### Step 1: Browse Market

* User sees available prediction markets

### Step 2: Submit Prediction

* Select YES/NO
* Enter stake
* Data encrypted locally
* Transaction sent

### Step 3: Wait for Resolution

* Market closes after deadline

### Step 4: View Outcome

* Market result displayed

### Step 5: Decrypt Result

* User decrypts:

  * whether they won
  * their reward

---

# 🏗️ 4. System Architecture

---

## 🧑‍💻 Frontend

* Handles encryption/decryption
* User interactions
* Wallet connection

### Responsibilities:

* Encrypt inputs before submission
* Decrypt personal outputs

---

## ⛓️ Smart Contract

### Responsibilities:

* Store encrypted predictions
* Perform FHE computations:

  * comparison
  * aggregation
* Manage market lifecycle

---

## 🔐 FHE Layer

### Components:

* Encrypted data types (`euint`, `ebool`)
* FHE operations:

  * addition
  * equality checks
  * conditional selection

---

## 🌐 Optional Oracle (Future)

* Provides real-world event outcomes

---

# ⚙️ 5. Technical Requirements

---

## 🧱 Smart Contract

* Support encrypted data types
* Functions:

  * `createMarket()`
  * `submitPrediction()`
  * `resolveMarket()`
  * `claimReward()`

---

## 🔐 Encryption

* Client-side encryption required
* No plaintext data sent on-chain

---

## ⚡ Performance

* Minimize FHE operations (expensive)
* Optimize storage of encrypted values

---

## 🔑 Access Control

* Only creator/admin resolves market
* Users can only decrypt their own data

---

# 🧪 6. MVP Scope (Wave 1)

---

## ✅ Included

* YES/NO markets
* Encrypted predictions
* Encrypted stake submission
* Manual market resolution
* Basic reward logic

---

## ❌ Excluded

* Complex market types
* Automated oracles
* Advanced UI/UX
* Multi-token support

---

# 🛣️ 7. Roadmap

---

## 🔹 Wave 2

* Multiple markets
* Better aggregation logic
* Improved UI

---

## 🔹 Wave 3

* Oracle integration
* Dynamic payout models

---

## 🔹 Wave 4

* Selective disclosure
* Analytics dashboard

---

## 🔹 Wave 5

* Production-ready deployment
* Multi-chain support

---

# 🎯 8. Success Metrics

---

## 📊 Technical

* Successful encrypted submission rate
* Correct FHE computation outcomes

---

## 👥 User

* Number of predictions submitted
* Market participation rate

---

## 💰 Economic

* Total value staked
* Reward distribution accuracy

---

# ⚠️ 9. Risks & Mitigations

---

## ❗ FHE Complexity

* Mitigation: Keep logic minimal for MVP

---

## ❗ Gas Costs

* Mitigation: Optimize encrypted operations

---

## ❗ UX Complexity

* Mitigation: Clear messaging around encryption

---

# 🧠 10. Key Differentiator

---

> ShadowMarket is not just a prediction market — it is a **confidential belief system** where users can express and monetize insights without exposing strategy.

---

# 🚀 11. One-Line Pitch

> A privacy-first prediction market where forecasts and stakes remain encrypted, and outcomes are computed on-chain using FHE without revealing individual positions.

---

# 💬 12. Final Note

Privacy is the missing primitive in prediction markets.

ShadowMarket introduces it as a default — not an afterthought.
