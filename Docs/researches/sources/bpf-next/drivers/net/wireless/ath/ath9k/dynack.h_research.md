# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/dynack.h

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dynack.h`
- Purpose: declaration-only interface for ath9k “dynamic ACK timeout” support, centered on timestamp ring buffers for matching TX status and ACK RX timing.
- Important symbols: `ATH_DYN_BUF` fixed ring size; `ath_dyn_rxbuf`, `ath_dyn_txbuf`, `ath_dynack`; `ts_info` and `haddr_pair` are the per-entry correlation payloads.
- Configuration: `CONFIG_ATH9K_DYNACK` gates the real API; otherwise all hooks become no-op inline stubs.
- Dependencies: forward-declares `ath_hw`/`ath_node`, but exported APIs also depend on `sk_buff`, `ath_tx_status`, and `ieee80211_sta` types from surrounding driver/mac80211 headers.
- Integration role: a per-HW state block with `nodes` list and `qlock`, intended to be called from RX/TX datapath sampling points.
- Risks/study notes: only data layout and hooks are visible here; actual timeout computation and node-list lifecycle live elsewhere. Ring size is small and fixed, so overwrite behavior matters in implementation.
