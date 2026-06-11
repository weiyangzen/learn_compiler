# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_rx.c

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_rx.c`
- Purpose: main ath11k RX datapath implementation. It covers RX buffer/ring provisioning, REO/TID queue lifecycle, normal packet receive, RX error handling, HTT event parsing, fragment reassembly, and monitor/full-monitor processing.
- Important symbols/configuration: many `static inline` helpers abstract HAL RX descriptor parsing through `ab->hw_params.hw_ops`; `ATH11K_DP_RX_FRAGMENT_TIMEOUT_MS` drives fragment expiry; RX/TID lifecycle centers on `ath11k_peer_rx_tid_setup()`, `ath11k_peer_rx_tid_delete()`, `ath11k_dp_rx_frag_h_mpdu()`, and `ath11k_dp_rx_h_defrag_reo_reinject()`.
- Normal RX integration: `ath11k_dp_process_rx()` reaps REO destination rings, resolves `buf_id` via `idr`, unmaps DMA, builds per-radio MSDU queues, then `ath11k_dp_rx_process_msdu()` validates TLVs/lengths, coalesces multi-buffer MSDUs, decodes PPDU/MPDU metadata, and `ath11k_dp_rx_deliver_msdu()` hands packets to mac80211 via `ieee80211_rx_napi()`.
- Control/metadata integration: `ath11k_dp_htt_htc_t2h_msg_handler()` dispatches HTT target-to-host events such as peer map/unmap, PPDU stats, pktlog, extended stats, and backpressure. `ath11k_dp_htt_tlv_iter()` is the generic TLV walker used by PPDU stats parsing.
- Error/edge handling: separate paths exist for REO exception (`ath11k_dp_process_rx_err()`), WBM release errors (`ath11k_dp_rx_process_wbm_err()`), RXDMA error rings (`ath11k_dp_process_rxdma_err()`), null queue descriptor violations, TKIP MIC failures, and fragment defrag/reinjection.
- Monitor mode role: the file implements both legacy monitor status reaping and full monitor mode. Key flows are `ath11k_dp_rx_process_mon_status()`, `ath11k_dp_rx_mon_dest_process()`, and `ath11k_dp_full_mon_process_rx()`, with PPDU matching between status and destination rings.
- Dependencies: Linux networking primitives (`sk_buff`, NAPI, timers, DMA, IDR, spinlocks), mac80211/802.11 helpers, HAL SRNG/descriptor helpers, peer tables, WMI reorder queue setup, debugfs stats, and REO command submission from `dp_tx.c`.
- Risks: heavy lock/DMA lifetime complexity (`base_lock`, `data_lock`, per-ring `srng->lock`, `idr_lock`); many hardware-mode branches (`rxdma1_enable`, `full_monitor_mode`, `rx_mac_buf_ring`); fragment/defrag correctness depends on sequence control, PN monotonicity, timer cleanup, and link-desc recycling; error paths are easy to leak or double-return descriptors if modified carelessly.
- Study notes: useful entry points are `ath11k_dp_process_rx()` for standard RX, `ath11k_dp_process_rx_err()` for fragment/error routing, `ath11k_peer_rx_tid_setup()` for BA/REO setup, and `ath11k_dp_rx_process_mon_rings()` for monitor flow.
