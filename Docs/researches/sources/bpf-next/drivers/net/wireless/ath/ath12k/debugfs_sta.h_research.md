# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_sta.h

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_sta.h`
- Purpose: small debugfs-station header that declares the link-sta debugfs add hook and the RX stats buffer size.
- Important symbols: `ATH12K_STA_RX_STATS_BUF_SIZE` and `ath12k_debugfs_link_sta_op_add()`.
- Dependencies/config: includes `mac80211.h` and `core.h`; the function declaration is only present under `CONFIG_ATH12K_DEBUGFS`.
- Integration role: compile-time interface between generic ath12k station/link handling and the debugfs implementation in `debugfs_sta.c`.
- Risks/study notes: no logic here; the main thing to track is the config guard, since callers must tolerate the symbol being absent when debugfs is disabled.
