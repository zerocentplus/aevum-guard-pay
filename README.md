# AevumGuard — Non-Custodial tUSD8 Guardrails for AI Agents

![Solidity](https://shields.io^0.8.20-bef264?style=flat-square)
![Network](https://shields.io)
![Standard](https://shields.io)
![Security](https://shields.io)

**Live Interactive Dashboard & Contract Inspector:** [zerocentplus.github.io/aevum-guard-pay](https://zerocentplus.github.io/aevum-guard-pay/)  
**Audit Hub & Portfolio:** [zerocentplus.framer.website](https://zerocentplus.framer.website/)

---

## Overview

**AevumGuard** enforces deterministic, on-chain least-privilege guardrails around `tUSD8` payments executed by autonomous AI agents or automated scripts—without ever taking custody of user funds.

### Deployed Contracts (QDAY Aevum Testnet • Chain ID `44005`)
* **AevumGuard Contract:** `0xc838216791017805FC35a1ECfc85712c8994EEEF`
* **Settlement Token (`tUSD8`):** `0x45650B58F1843089A91ebA4265347AFd7233485`

---

## Core Security Controls

1. **Per-Transaction Spend Cap (`maxPerTx`):** Rejects any single payment exceeding the configured threshold (`ExceedsPerTxCap`).
2. **Cumulative Session Budget (`totalBudget`):** Tracks cumulative spend per session and blocks overspending (`ExceedsSessionBudget`).
3. **Time-Bounded Expiration (`expiresAt`):** Automatically invalidates agent permissions once the session timestamp expires (`SessionExpired`).
4. **Merchant Allowlists (`allowedMerchants`):** Restricts payouts strictly to pre-approved merchant addresses (`MerchantNotAllowed`).
5. **Instant Owner Kill-Switch (`revokeSession`):** Allows the wallet owner to revoke agent access in a single transaction (`SessionRevoked`).


### Decentralized IPFS Hosting
* **Immutable CID:** `bafybeialer6yagqin2e5q3djqoacebbtesdygtn6x4oemkxmtjhbxxkple`
* **Public IPFS Gateway:** https://bafybeialer6yagqin2e5q3djqoacebbtesdygtn6x4oemkxmtjhbxxkple.ipfs.inbrowser.link




