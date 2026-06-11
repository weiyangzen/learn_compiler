# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_tx.c

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_tx.c`
- Purpose: main TX datapath and HTT command/control implementation. It covers packet enqueue, completion handling, REO command submission, HTT ring setup, PPDU/ext-stats requests, and monitor RX filter configuration.
- Important symbols/configuration: `ath11k_dp_tx()` is the data transmit entry point; `ath11k_dp_tx_get_encap_type()` chooses RAW/native-WiFi/Ethernet encap; `ath11k_dp_tx_send_reo_cmd()` submits REO commands and tracks completions; `ath11k_dp_tx_htt_srng_setup()` programs firmware-visible SRNG metadata.
- TX data path: `ath11k_dp_tx()` selects a TCL ring, allocates a per-packet IDR entry, fills `hal_tx_info`, optionally rewrites native WiFi QoS headers, DMA-maps the skb, writes a TCL descriptor, and increments `num_tx_pending`. Ring retry logic is gated by `ab->hw_params.tcl_ring_retry`.
- Completion path: `ath11k_dp_tx_completion_handler()` drains WBM completion rings into a software FIFO, parses `hal_tx_status`, resolves the original skb by descriptor cookie, updates cached per-peer stats/rates, and reports status through mac80211. HTT/FW-originated completions are handled separately by `ath11k_dp_tx_process_htt_tx_complete()`.
- REO/control integration: RX code depends on `ath11k_dp_tx_send_reo_cmd()` for TID queue update/delete/cache flush workflows. This file also emits HTT version requests, PPDU stats requests, extended stats requests, RX filter setup, and full monitor mode config commands.
- Dependencies: HAL TX descriptor builders, HTC transport, peer lookup, mac80211 TX status APIs, core HW params, debugfs STA stats, and ring ID/type translation logic shared with RX monitor configuration.
- Risks: correctness hinges on consistent IDR/DMA cleanup across multiple failure branches; completion handling mixes FW and TQM sources; raw mode adds encryption/MIC special cases; ring selection retry can obscure backpressure issues if stats are not watched.
- Study notes: read `ath11k_dp_tx()` with `ath11k_dp_tx_completion_handler()` as a pair, then `ath11k_dp_tx_htt_srng_setup()` and `ath11k_dp_tx_htt_monitor_mode_ring_config()` for firmware-facing setup.
