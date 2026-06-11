# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_sta.c

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_sta.c`
- Purpose: exposes per-link station RX statistics through debugfs and provides a debugfs write path to reset those counters.
- Important symbols: `ath12k_dbg_sta_dump_rate_stats()` formats rate histograms; `ath12k_dbg_sta_dump_rx_stats()` reads peer RX stats from DP state; `ath12k_dbg_sta_reset_rx_stats()` resets them; `fops_rx_stats`/`fops_reset_rx_stats` back the debugfs files; `ath12k_debugfs_link_sta_op_add()` creates the entries.
- Dependencies/config: pulls in `debugfs_sta.h`, `core.h`, `peer.h`, `debugfs_htt_stats.h`, `debugfs.h`, and `dp_cmn.h`. It depends on `ath12k_debugfs_is_extd_rx_stats_enabled()`, `ath12k_dp_link_peer_find_by_addr()`, and `ath12k_dp_link_peer_reset_rx_stats()`.
- Integration role: this is the user-facing debugfs presentation layer for RX stats already accumulated in the DP peer object. It is wired into link-sta add flow and only activates when extended RX stats are enabled.
- Risks/study notes: the read path holds `dp->dp_lock` while formatting the full output buffer, so a slow debugfs read can extend lock hold time. `he_rates_avail` is computed and threaded through but unused in the visible formatter. The detailed `rx_rate[bw][gi][nss][mcs]` report only iterates `mcs` up to `HAL_RX_MAX_MCS_HT`, while separate counters print HE/EHT ranges, so study both representations before assuming full per-MCS coverage.
