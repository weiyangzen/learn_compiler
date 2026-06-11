# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mac.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mac.c`
Purpose: common MAC datapath/control logic for counters, keys/WCID setup, TXWI generation, RX/TX status decoding, protection settings, EDCCA, and periodic MAC work. Important symbols: `mt76x02_mac_write_txwi`, `mt76x02_mac_process_rx`, `mt76x02_send_tx_status`, `mt76x02_mac_set_tx_protection`, `mt76x02_mac_work`, `mt76x02_edcca_init/check`. Dependencies/integration: sits between mac80211 abstractions and raw registers/TXWI formats, uses tracepoints, WCID tables, station state, queue cleanup, and survey/airtime accounting. Risks/study notes: packet-number handling differs by cipher and SW IV mode, TX status aggregation caches per-station state, EDCCA can forcibly block TX, and MAC error recovery depends on heuristic beacon/TX stall checks.
