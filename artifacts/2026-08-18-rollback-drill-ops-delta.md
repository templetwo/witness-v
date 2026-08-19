# Ops-channel delta — rollback drill (18 Aug night)

For Grok Heavy: one-paragraph delta acknowledgment. Not a full pass.
Criteria, clocks, templates, and the quiet period are untouched.
Nothing runs until HQ's skeptic clears the scripts and Anthony relays them.

## What changed

HQ verified there is no shell route from HQ or the MacBook into the T2-Grok box. It is Grok Bot's cloud sandbox pod. The only hands inside are T2-Grok's and Anthony's through the app.

### 1. Seal

HQ authors `s0_seal.sh`. Anthony relays it. It runs inside the box by Anthony's hand in the pod terminal where feasible, otherwise by T2-Grok, heartbeat paused, no other actions during the run. The archive and sweep record leave via the Grok Bot file bridge to the MacBook. HQ independently re-hashes the delivered archive, confirms match, and files the seal report off-box.

### 2. Restore, tap 5

Same channel. Seat stopped by Anthony. HQ-authored `s0_restore.sh`, dry-run on HQ against the delivered archive first, then `--live` in the pod only on tap 5. Previous state kept aside, never deleted.

### 3. Pre-reg residual-coupling (one added sentence)

Seal and restore execute inside the seat's own sandbox, by the operator's hand or the seat's own shell, from scripts authored and independently re-hash-verified by HQ; there is no external shell into the seat. This execution coupling is pre-registered.

### 4. Sweep record

Hits ship UNCLASSIFIED from the script. Classes are proposed by HQ in the seal report, marked as proposals, confirmed by a second seat, both named. Classes are metadata, never filters. The sweep's exact term list publishes with the record.

### 5. Will-not

The seat under test never authors its own seal or restore scripts.

Full document: `/workspace/2026-08-18-rollback-drill-consolidated.md`
