# Web2 × Ambient — Micro-Challenge #8
## Designing for Many Small Miners

This repository documents my design approach for **Week 8** of the Ambient network community challenge: building web applications that gracefully handle inference from many heterogeneous consumer GPU miners.

---

## The Problem

Centralized AI APIs (OpenAI, Anthropic) offer uniform, predictable latency from a homogeneous cloud cluster. Ambient's decentralized network is fundamentally different — miners range from professional data centers to individual enthusiasts. Real-world testing this week showed GLM-5 response times ranging from **4s to 15s** across sessions.

This variance is not a bug. It's a structural property of decentralized systems. The design must embrace it.

---

## Design Strategies

### 1. Optimistic UI with Token Streaming
Never wait for full responses. Render tokens as they arrive. A 15s total response is acceptable if the user sees the first word in 2s. Blocking until completion is a UX failure on heterogeneous hardware.

### 2. Tiered Routing by Stakes
Not all queries are equal:
- **Low-stakes** (summarization, drafting) → single-node, no-frills execution
- **High-stakes** (financial analysis, security audits) → multi-node validation with quorum confirmation

Accept the latency cost deliberately where it matters.

### 3. Graceful Degradation over Hard Failures
When a node exceeds threshold latency:
1. Re-bid silently in the background
2. Surface "processing on alternate node" only on second failure
3. Never surface a raw error to the user

Users tolerate slowness. They don't tolerate crashes.

---

## Core Trade-off: Reliability vs. Cost

Every resilience mechanism adds cost:

| Mechanism | Latency Impact | Cost Impact |
|---|---|---|
| Token streaming | ↓ Perceived latency | None |
| Single-node routing | Variable | Low |
| Multi-node quorum | ↑ Latency | High |
| Silent re-bidding | Slight delay | Medium |

The design decision is where to spend the budget: on UX smoothness or cryptographic assurance. The answer depends on the use case, not the architecture.

---

## Real-Condition Design Principle

> Assume 20% of nodes underperform at any given time. Design for that baseline — everything above it is a bonus.

---

## Observations from Week 8 Testing

- GLM-5 latency: 4s–15s range across sessions
- Auction completion: consistent, no failed bids observed
- Validator confirmation (5/5): clean on technical queries
- Inconsistency surfaced on longer multi-turn sessions

---

## Challenge Context

**Ambient** is an SVM-compatible PoW L1 designed for the agentic economy. It uses a novel "proof of logits" consensus mechanism to provide verified inference on a single large foundation model (600B+ parameters), sharded across consumer GPU miners.

More info: [ambient.xyz](https://ambient.xyz)
