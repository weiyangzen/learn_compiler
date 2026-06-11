# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.h`
- Purpose: public monitor-path API for Wi-Fi 7 datapath code.
- Important symbols/config: declares `ath12k_wifi7_dp_mon_process_ring()` and `ath12k_wifi7_dp_mon_tx_parse_mon_status()`.
- Dependencies: `hw.h`, `struct ath12k_dp`, `struct ath12k_pdev_dp`, monitor-mode enum, and monitor data structs from included parent headers.
- Integration role: lets `wifi7/dp.c` and other DP code invoke Wi-Fi 7-specific monitor handlers.
- Risks: none here; all complexity is in `dp_mon.c`.
- Study notes: only RX monitor processing and TX monitor status parsing are exposed.
