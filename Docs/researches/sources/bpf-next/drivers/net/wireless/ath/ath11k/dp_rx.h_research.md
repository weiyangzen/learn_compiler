# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_rx.h

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_rx.h`
- Purpose: public RX datapath interface and small RX-specific format definitions shared across ath11k datapath code.
- Important symbols/configuration: `DP_RX_MPDU_ERR_*` bitmask values encode decoded RX attention errors; `enum dp_rx_decap_type` names hardware decapsulation modes; `DP_MAX_NWIFI_HDR_LEN` bounds native WiFi header rebuild storage.
- Data structures: `ath11k_dp_amsdu_subframe_hdr` and `ath11k_dp_rfc1042_hdr` describe on-wire/subframe headers used during undecapsulation and A-MSDU handling in `dp_rx.c`.
- Integration role: exports lifecycle/setup APIs for REO/RX rings, TID setup/cleanup, HTT RX handlers, monitor processing, pktlog timer control, and RX buffer replenishment. `dp_tx.c` depends on the REO/TID prototypes indirectly through shared datapath flows.
- Dependencies: pulls in `core.h`, `rx_desc.h`, and `debug.h`; its API surface assumes the core datapath types (`ath11k`, `ath11k_base`, `dp_rxdma_ring`, `hal_pn_type`, `napi_struct`) exist there.
- Risks: this header exposes a broad surface area; changing decap enums, error bits, or function signatures can silently desynchronize `dp_rx.c`, HTT/WMI callers, and monitor/error paths.
- Study notes: use this file as the RX API map; most runtime behavior lives in `dp_rx.c`.
