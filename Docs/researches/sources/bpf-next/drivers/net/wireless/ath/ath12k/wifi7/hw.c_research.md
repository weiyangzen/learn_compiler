# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hw.c

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hw.c`
- Purpose: Wi-Fi 7 hardware-family description and selection layer. It defines per-chip HW ops, ring masks, CE remap data, the large `ath12k_wifi7_hw_params[]` table, and the Wi-Fi 7 `ieee80211_ops.tx` path.
- Important symbols: `qcn9274_ops`, `wcn7850_ops`, `qcc2072_ops`, `ath12k_wifi7_hw_ring_mask_*`, `ath12k_wifi7_hw_params[]`, `ath12k_wifi7_mac_op_tx()`, `ath12k_ops_wifi7`, `ath12k_wifi7_hw_init()`.
- Dependencies: pulls in many core ath12k modules: debug/core/CE/MHI/DP/WMI/WOW/mac80211 helpers, plus local HAL/DP headers.
- Integration role: this is the central Wi-Fi 7 platform binding. Probe/init selects an entry from `ath12k_wifi7_hw_params`, installs chip ops/ring topology/WMI/MHI config, and assigns Wi-Fi 7-specific tx behavior.
- Risks: `ath12k_wifi7_mac_op_tx()` is complex and highly stateful, especially for MLO multicast replication, peer lookup, protected-bit handling, and link selection. Lock ordering between `dp_lock` and `peer_lock` is visible and worth auditing. Hardware parameter tables are configuration-critical and easy to skew across chips.
- Study notes: `ath12k_wifi7_mac_op_tx()` is the most behavior-heavy code in this subset. For platform understanding, read `ath12k_wifi7_hw_params[]` entry-by-entry; it encodes firmware paths, capabilities, ring counts, MLO defaults, and power-management policy.
