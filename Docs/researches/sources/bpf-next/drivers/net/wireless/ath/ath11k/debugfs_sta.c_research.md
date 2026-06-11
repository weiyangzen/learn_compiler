# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_sta.c

Source group: `group-002731-05b32c2f3af9`
Grouped report: `Docs/researches/groups/group-002731-05b32c2f3af9_research.md`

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
