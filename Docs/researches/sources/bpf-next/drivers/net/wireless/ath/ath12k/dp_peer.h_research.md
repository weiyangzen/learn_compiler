# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_peer.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_peer.h`
- Purpose: peer data structure definitions and public datapath peer APIs.
- Important symbols:
  - `ATH12K_PEER_ML_ID_VALID` and `ATH12K_DP_PEER_ID_INVALID`: peer ID encoding rules.
  - RX stats models: `ath12k_rx_peer_rate_stats`, `ath12k_rx_peer_stats`, `ath12k_dp_peer_stats`.
  - `DECLARE_EWMA(avg_rssi, 10, 8)`: moving-average RSSI support.
  - `struct ath12k_dp_link_peer`: per-link state, RCU/rhash linkage, link stats, authorization/MLO flags, RX TID state bitmap.
  - `struct ath12k_dp_peer`: STA-level security, per-link mapping, reorder queues/TIDs.
- Dependencies: includes `dp_rx.h`, so peer objects embed RX reorder/fragment state.
- Integration role: defines the shared state consumed by RX, monitor RX, TX completion/statistics, and peer management.
- Risks: structure fields are used under mixed protection regimes (`dp_lock`, RCU, comments mention `ab->data_lock` for some fields), so readers need to know which subset is safe in which context.
- Study notes: `peer_stats.rx_stats` is optional and allocated only when extended RX stats are enabled; many monitor stats update paths guard on it.
