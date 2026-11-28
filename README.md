# Newsatoshi Community App Store for Umbrel

Official 1-click Umbrel Community App Store for dual **Bitcoin (BTC) + Newsatoshi Mainnet v2 (LOVE)** AuxPoW merge-mining (`chainid = 20051`, `0xfabe6d6d` Namecoin-compatible coinbase tag, `0%` fee, `$0` extra electricity).

## 1-Click Install on Umbrel OS

1. Open your Umbrel dashboard → **App Store** → click the **`⋯` (Community App Stores)** menu in the top-right corner.
2. Paste this repository URL and click **Add**:
   ```
   https://github.com/theguysaccount/newsatoshi-umbrel-store
   ```
3. Open **Newsatoshi Community App Store** and install **Newsatoshi BTC+LOVE AuxPoW Merge-Miner**.
4. Point your home **Bitaxe, NerdQAxe, Antminer, or WhatsMiner** at:
   - **Stratum URL:** `stratum+tcp://umbrel.local:3333`
   - **Worker / Username:** `<your_74_char_ns1_shielded_address>.bitaxe1`
   - **Password:** `x` (Bitaxe auto-VarDiff) or `d=65536` / `d=524288` for larger ASICs

## What It Runs

- **`ghcr.io/theguysaccount/newsatoshi-node:v1.2.5`** (`linux/amd64` + `linux/arm64`) — canonical Newsatoshi Mainnet v2 (`nsM2`, `v1.2.5`) verifying node pinned via NSPQ2 SLH-DSA peer keys.
- **`ghcr.io/theguysaccount/newsatoshi-auxpow-stratum:v1.2.5`** (`linux/amd64` + `linux/arm64`) — zero-fee BIP-320 AsicBoost Stratum v1 bridge wired directly to your Umbrel Bitcoin Node (`bitcoind`) RPC.

## Links

- Mining & Daemon Guide: https://newsatoshi.org/mine/
- Cross-Chain Hub: https://newsatoshi.org/connect/
- Source & Verification: https://github.com/theguysaccount/newsatoshi-commons/tree/main/auxpow-stratum
