# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_htt.c

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_htt.c`
- Purpose: HTT transport implementation for DP. It connects the HTC HTT service, formats host-to-target HTT control messages, parses selected target-to-host TLVs/events, and updates peer/pdev stats from PPDU reports.
- Important symbols: `ath12k_dp_htt_connect()`, `ath12k_dp_htt_htc_t2h_msg_handler()`, `ath12k_dp_htt_tlv_iter()`, `ath12k_htt_pull_ppdu_stats()`, `ath12k_update_per_peer_tx_stats()`, `ath12k_dp_tx_htt_srng_setup()`, `ath12k_dp_tx_htt_h2t_ver_req_msg()`, `ath12k_dp_tx_htt_h2t_ext_stats_req()`, and the RX/TX monitor filter setup helpers.
- Dependencies/config: depends on HTC transport, peer lookup helpers, HAL SRNG parameter helpers, debugfs ext-stats hooks, and DP peer/pdev state. HTT message/bitfield definitions come from `dp_htt.h`.
- Integration role: outbound path for SRNG/monitor/stats setup messages and inbound dispatcher for version, peer map/unmap, PPDU stats, extended stats, and MLO timestamp offset indications.
- Risks/study notes: `ath12k_dp_htt_tlv_iter()` only short-circuits on `-ENOMEM`; other iterator errors like `-EINVAL` are effectively ignored and the function still returns `0`, which weakens parse-error propagation. In `ath12k_dp_tx_htt_tx_filter_setup()`, the visible `tx_mon_data_filter` and `tx_mon_ctrl_filter` branches appear to program `CTRL` and `DATA` packet types respectively, which is worth verifying. PPDU delay-BA backup/restore also depends on peer-local transient state (`delayba_flag`) across multiple events.
