# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/debugfs_sta.c

Source group: `group-002722-375ff7a9ab1b`
Grouped report: `Docs/researches/groups/group-002722-375ff7a9ab1b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/debugfs_sta.c`

Purpose: per-station debugfs support and station-scoped statistics accumulation for ath10k. It updates RX/TID and RX-duration counters from HTT/FW events, exposes manual aggregation controls (`addba`/`delba`), peer debug triggering, power-save state, TID stats dumps, and optional per-peer TX stats.

Important symbols/configuration:
- `ath10k_sta_update_rx_tid_stats_ampdu()` and `ath10k_sta_update_rx_tid_stats()` bucket RX aggregation/error counters into `struct ath10k_sta_tid_stats`.
- `ath10k_sta_update_rx_duration()` switches between legacy and extended firmware stats lists via `stats->extended`.
- Debugfs handlers: `fops_aggr_mode`, `fops_addba`, `fops_addba_resp`, `fops_delba`, `fops_peer_debug_trigger`, `fops_tid_stats_dump`, `fops_tx_stats`, `fops_peer_ps_state`.
- `PRINT_TID_STATS` formats masked TID counters using `ar->sta_tid_stats_mask`.
- `ath10k_sta_add_debugfs()` conditionally creates `tx_stats` only when peer stats and extended TX stats are enabled.

Dependencies:
- mac80211 station lookup and frame parsing: `ieee80211_find_sta_by_ifaddr()`, `ieee80211_is_data*()`, QoS TID extraction.
- WMI control path: `ath10k_wmi_addba_send()`, `ath10k_wmi_addba_set_resp()`, `ath10k_wmi_addba_clear_resp()`, `ath10k_wmi_delba_send()`, `ath10k_wmi_peer_set_param()`.
- Driver locking/state: `ar->conf_mutex`, `ar->data_lock`, RCU, `ATH10K_STATE_ON`.

Integration role:
- Bridges HTT RX indications / FW peer stats into user-readable debugfs views.
- Gives operators a manual override for aggregation negotiation on a single station, useful for interop/debug.
- Surfaces station TX-rate histogram data already collected elsewhere (`arsta->tx_stats`).

Risks:
- `ath10k_dbg_sta_read_peer_debug_trigger()` uses `char buf[8]` but formats a much longer help string; `scnprintf()` truncates safely, but the visible text will be incomplete.
- `ath10k_sta_update_extd_stats_rx_duration()` and legacy variant update `arsta->rx_duration` under RCU but without `data_lock`; correctness depends on wider concurrency assumptions not shown here.
- TID mask checks use `tid > IEEE80211_NUM_TIDS` in one path and loop `<= IEEE80211_NUM_TIDS`; this suggests the mask may intentionally include the non-QoS bucket, but it is easy to misread.

Study notes:
- Read this together with `struct ath10k_sta`, `struct ath10k_sta_tid_stats`, and firmware stats definitions to understand counter ownership.
- The debugfs ABI here is plain text and ad hoc; scripts consuming it must tolerate formatting changes and conditional file presence.
