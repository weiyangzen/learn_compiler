# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/dp.c

Source group: `group-002731-05b32c2f3af9`
Grouped report: `Docs/researches/groups/group-002731-05b32c2f3af9_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp.c`

Purpose: core ath11k datapath setup/teardown and ring servicing logic. It manages HTT control endpoint hookup, peer RX datapath setup, SRNG allocation/configuration, link descriptor infrastructure, per-pdev DP allocation, NAPI ring servicing, and shadow-register timer maintenance.

Important symbols/configuration:
- Peer lifecycle: `ath11k_dp_peer_setup()` programs default routing, sets up RX TIDs for all `0..IEEE80211_NUM_TIDS`, and creates RX defrag context; `ath11k_dp_peer_cleanup()` tears RX TIDs down and clears `peer->dp_setup_done`.
- SRNG management: `ath11k_dp_srng_setup()`, `ath11k_dp_srng_cleanup()`, `ath11k_dp_srng_common_setup()`, `ath11k_dp_srng_common_cleanup()`.
- MSI routing: `ath11k_dp_srng_calculate_msi_group()` and `ath11k_dp_srng_msi_setup()` map ring type/number to external IRQ group masks.
- Link descriptors: `ath11k_wbm_idle_ring_setup()`, `ath11k_dp_link_desc_setup()`, bank alloc/free helpers, and scatter-idle-list setup for large descriptor spaces.
- Runtime service loop: `ath11k_dp_service_srng()` dispatches TX completions, RX error, RX data, monitor rings, REO status, RXDMA errors, and refill replenishment within NAPI budget.
- Lifecycle entry points: `ath11k_dp_alloc()`, `ath11k_dp_free()`, `ath11k_dp_pdev_pre_alloc()`, `ath11k_dp_pdev_alloc()`, `ath11k_dp_pdev_free()`, `ath11k_dp_htt_connect()`.
- TX metadata / vdev mode setup: `ath11k_dp_vdev_tx_attach()` and `ath11k_dp_update_vdev_search()`.
- Shadow register timers: `ath11k_dp_shadow_init_timer()`, `ath11k_dp_shadow_start_timer()`, `ath11k_dp_shadow_stop_timer()`, `ath11k_dp_shadow_timer_handler()`.

Dependencies:
- Tight coupling with HAL, WMI, HTC, RX/TX submodules, peer management, hardware params, IRQ ring masks, DMA allocators, and kernel timer/NAPI/IDR primitives.
- Uses many helpers defined elsewhere: `ath11k_hal_srng_*`, `ath11k_dp_rx_*`, `ath11k_dp_tx_completion_handler()`, `ath11k_peer_rx_tid_*`, `ath11k_wmi_set_peer_param()`, `ath11k_htc_connect_service()`, etc.

Integration role:
- This is the datapath spine of ath11k. It owns ring memory, ring HW registration, interrupt/NAPI work routing, and the per-peer RX queue setup required before traffic flows.
- It also establishes the HTT data service endpoint used by higher-level HTT messaging, including debug/statistics traffic.
- `ath11k_dp_vdev_tx_attach()` feeds HTT/TCL metadata consumed by transmit path logic.

Risks:
- Error unwinding is complex; partial setup failures rely on matching cleanup paths.
- `ath11k_dp_srng_setup()` can leak allocated DMA memory on `ath11k_hal_srng_setup()` failure unless later global cleanup runs.
- MSI group computation depends on ring masks and ring numbering conventions; subtle off-by-one behavior exists (`ring_num + mac_id`, REO destination comment, release ring special case).
- Scatter idle-link setup and descriptor bank accounting are size/alignment sensitive and easy to break with parameter changes.
- `ath11k_dp_service_srng()` mixes multiple budgets and ring families; starvation or under-service bugs would be hard to diagnose.
- Shadow timer behavior depends on correct locking and HW capability gating.

Study notes:
- Read in layers: peer setup, SRNG setup, link-desc setup, pdev alloc/free, NAPI service loop, shadow timers.
- The comments around routing, scatter mode, and shadow register updates are important for hardware reasoning.
- The DP object graph in `dp.h` is useful while reading this file; many functions populate those exact fields.
