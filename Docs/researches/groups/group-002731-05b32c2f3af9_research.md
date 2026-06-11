## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.h`

Purpose: host-side ABI description for ath11k HTT extended statistics exposed through debugfs. This header is mostly protocol/schema: TLV tag IDs, bitfield macros, fixed-size limits, and packed structs matching firmware-emitted statistics payloads.

Important symbols/configuration:
- `enum htt_tlv_tag_t` is the central TLV namespace for TX/RX/pdev/peer/PHY/backpressure/debug stats. Tag values are part of the host/firmware contract.
- `HTT_STATS_COOKIE_*`, `HTT_STATS_MAGIC_VALUE` support request/response matching and validation.
- Many `*_MAX_*` constants size histograms and arrays; variable-length TLVs rely on request/response lengths rather than C array bounds.
- Peer stats control types are defined by `enum htt_peer_stats_req_mode` and `enum htt_peer_stats_tlv_enum`.
- Debugfs entry points are conditionally declared under `CONFIG_ATH11K_DEBUGFS`, with stubbed no-op fallbacks otherwise.

Dependencies:
- Uses kernel bitfield helpers (`GENMASK`, `BIT`, `FIELD_*` style consumers elsewhere), `DECLARE_FLEX_ARRAY`, packed structs, fixed-width integer types.
- References `struct htt_mac_addr`, `struct ath11k`, `struct ath11k_base`, and `struct sk_buff`, so it depends on broader ath11k HTT/DP type definitions.
- Several comments explicitly document firmware-side histogram semantics, so consumers must follow FW TLV length rules exactly.

Integration role:
- Shared contract between HTT stats request/response handling and debugfs formatting/parsing code.
- Supplies the layout for peer stats used by `debugfs_sta.c` when requesting `htt_peer_stats`.
- Also defines the exported debugfs HTT stats API used elsewhere in ath11k.

Risks:
- ABI fragility: tag numbers and struct layouts must stay aligned with firmware.
- Many variable-length TLVs have only comment-based expected lengths; parser bugs can cause overread/underrun if lengths are trusted incorrectly.
- Several fields pack multiple logical values into one `u32`; decoding mistakes are easy.
- The file is very broad, so it is easy to use the wrong TLV variant (`*_v1`, peer/TID variants, OFDMA/MU-MIMO expansions).

Study notes:
- Read this as a schema file, not algorithmic code.
- Track families: TX pdev, TX hwq, peer/TID, TQM, TX-DE, ring/SRNG, RX pdev/soc, PHY, sounding/TxBF.
- Comments around histogram bins and packed fields are high-value; they explain how FW expects host parsers to interpret payloads.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_sta.c`

Purpose: implements per-station debugfs operations for ath11k, including formatted TX/RX stats dumps, HTT peer stats retrieval, packet logging selection, aggregation control, peer power-save visibility, and optional CFR capture control.

Important symbols/configuration:
- `ath11k_debugfs_sta_add_tx_stats()` accumulates per-peer TX stats into `arsta->tx_stats`, splitting by HE/VHT/HT/legacy, BW, NSS, GI, success/fail/retry/AMPDU, and total TX duration.
- `ath11k_dbg_sta_dump_tx_stats()` and `ath11k_dbg_sta_dump_rx_stats()` render accumulated per-station counters into debugfs-readable text buffers.
- `ath11k_dbg_sta_open_htt_peer_stats()` allocates `debug_htt_stats_req`, sets peer MAC, and triggers `ath11k_debugfs_htt_stats_req()` for peer-focused firmware stats.
- `ath11k_write_htt_peer_stats_reset()` sends an HTT extended stats request with `HTT_PEER_STATS_REQ_MODE_FLUSH_TQM` and `ATH11K_HTT_PEER_STATS_RESET`.
- BA session control is exposed through `addba`, `addba_resp`, `delba`, and `aggr_mode`.
- Optional CFR capture handlers exist under `CONFIG_ATH11K_CFR`.
- `ath11k_debugfs_sta_op_add()` wires all debugfs files based on runtime feature bits and debugfs config.

Dependencies:
- Pulls in ath11k core, peer, debug, DP TX, and HTT stats headers.
- Calls WMI/DP helpers such as `ath11k_wmi_peer_set_cfr_capture_conf()`, `ath11k_wmi_pdev_peer_pktlog_filter()`, `ath11k_wmi_addba_send()`, `ath11k_wmi_delba_send()`, `ath11k_dp_tx_update_txcompl()`, and `ath11k_dp_tx_htt_h2t_ext_stats_req()`.
- Uses kernel locking heavily: `conf_mutex`, `data_lock`, `base_lock`, and `cfr.lock`.

Integration role:
- Bridges runtime datapath/mac80211 counters and firmware HTT/WMI control surfaces into operator-facing debugfs files under each station.
- Depends on stats collection elsewhere populating `arsta->tx_stats`, `arsta->rx_stats`, peer power-save fields, and HTT response buffers.
- The HTT peer stats path ties this file directly to the TLV schema from `debugfs_htt_stats.h` and HTT request definitions in `dp.h`.

Risks:
- Fixed dump buffer sizes (`4096`, `2 * 4096`) can truncate output for large tables; code clamps `len` after generation, so truncation is silent.
- `ath11k_debugfs_sta_add_tx_stats()` trusts `mcs`, `bw`, `nss`, and `gi` derived from `rate_info`; correctness depends on upstream bounds.
- The HTT peer stats open path stores one shared `ar->debug.htt_stats.stats_req`; concurrent readers could interfere if higher layers do not serialize.
- Many write handlers intentionally return `count` when state/mode prevents action, which hides ineffective writes from userspace.
- CFR and BA controls are feature- and state-sensitive; misuse can appear successful at the file API level without changing firmware state.

Study notes:
- The file is split cleanly by debugfs feature: TX stats, CFR, RX stats, HTT peer stats, pktlog, BA/aggr controls, power-save duration.
- Locking context matters more than formatting logic here.
- `ath11k_debugfs_sta_op_add()` is the quickest map of exposed per-station debugfs capabilities and their gating conditions.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_sta.h`

Purpose: small debugfs-station interface header declaring the per-station debugfs hooks and providing `CONFIG_ATH11K_DEBUGFS` stubs.

Important symbols/configuration:
- Public entry points: `ath11k_debugfs_sta_op_add()`, `ath11k_debugfs_sta_add_tx_stats()`, `ath11k_debugfs_sta_update_txcompl()`.
- Under `!CONFIG_ATH11K_DEBUGFS`, `ath11k_debugfs_sta_op_add` is defined as `NULL` and the stats helpers become empty inline stubs.

Dependencies:
- Includes mac80211 API plus ath11k `core.h` and `hal_tx.h`.
- Uses ath11k-specific station and per-peer TX status types.

Integration role:
- Lets the rest of ath11k call debugfs station helpers without sprinkling `#ifdef CONFIG_ATH11K_DEBUGFS` across call sites.
- The `NULL` macro for `ath11k_debugfs_sta_op_add` suggests callback-style registration elsewhere.

Risks:
- `#define ath11k_debugfs_sta_op_add NULL` is convenient but type-unsafe compared with a stub function; callers must treat it as an optional function pointer, not a normal callable symbol.
- Minimal surface means semantics are entirely in the `.c` file; this header is only a compile-time switchboard.

Study notes:
- This is an interface and config-gating file, not a logic file.
- When tracing per-station debugfs behavior, use this header only to find the public entry points and understand build-time elision.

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

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp.h`

Purpose: shared datapath and HTT interface header for ath11k. It defines DP object layouts, ring sizes/constants, descriptor bookkeeping, HTT H2T/T2H message formats, TLV/bitfield macros, and public DP function prototypes.

Important symbols/configuration:
- DP runtime structures: `dp_rx_tid`, `dp_reo_cmd`, `dp_srng`, `dp_rxdma_ring`, `dp_tx_ring`, `ath11k_mon_data`, `ath11k_pdev_dp`, `ath11k_hp_update_timer`, `ath11k_dp`.
- Ring sizing and topology constants (`DP_TCL_*`, `DP_REO_*`, `DP_RXDMA_*`, `DP_LINK_DESC_*`, `MAX_RXDMA_PER_PDEV`, `DP_TCL_NUM_RING_MAX`).
- HTT transmit metadata macros: `HTT_TCL_META_DATA_*`.
- HTT SRNG setup ABI: `enum htt_h2t_msg_type`, `enum htt_srng_ring_type`, `enum htt_srng_ring_id`, `struct htt_srng_setup_cmd`, associated bit masks.
- HTT PPDU stats ABI: `struct htt_ppdu_stats_*`, tag enums, user-rate helpers.
- HTT RX ring selection/full monitor configuration ABI: `struct htt_rx_ring_selection_cfg_cmd`, filter flag enums/macros, `struct htt_rx_full_monitor_mode_cfg_cmd`.
- HTT extended stats ABI: `struct htt_ext_stats_cfg_cmd`, `struct ath11k_htt_extd_stats_msg`, peer-info request defaults, `struct htt_ext_stats_cfg_params`.
- `ath11k_dp_get_mac_addr()` handles endianness-sensitive extraction from HTT packed MAC fields.

Dependencies:
- Includes `hal_rx.h`; assumes many HAL/ath11k core types are already known.
- Uses kernel macros and networking constants such as `ETH_ALEN`, `GENMASK`, `BIT`, timers, lists, DMA addresses, and skb headers.

Integration role:
- Central contract header between datapath implementation, HTT parser/builders, monitor mode, packet logging, and debug/statistics features.
- `debugfs_htt_stats.h` depends on `struct htt_mac_addr`; `debugfs_sta.c` uses HTT stats request defaults and peer-reset flags defined here.
- The prototypes expose the operational surface implemented in `dp.c`.

Risks:
- This mixes internal software state structs with firmware ABI structs; consumers must keep the distinction clear.
- Many bitfield macros are reused across code paths; using the wrong mask on the wrong word is easy.
- There is a duplicated definition of `HTT_TX_WBM_COMP_INFO0_REINJECT_REASON`, which is harmless if identical but indicates header-maintenance fragility.
- Ring counts and sizes are compile-time tuned; mismatches with hardware params or firmware expectations would surface as runtime corruption.
- Packed HTT structs require strict layout discipline across architectures.

Study notes:
- Treat the file as two halves: DP software model first, then HTT protocol definitions.
- The large comment blocks above HTT command structs are the most valuable part for understanding wire format and host/target responsibilities.
- When following code in `dp.c`, keep this header open for constant meanings, object fields, and message layout.
