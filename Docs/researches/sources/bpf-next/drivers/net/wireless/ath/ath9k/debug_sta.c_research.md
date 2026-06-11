# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/debug_sta.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/debug_sta.c`
Adds per-station debugfs views for aggregation state and received-rate distribution, and updates those rate stats from RX frames. Key symbols are `ath9k_sta_add_debugfs`, `read_file_node_aggr`, `read_file_node_recv`, and `ath_debug_rate_stats`; rate accounting splits HT20/40, SGI/LGI, CCK short/long preamble, and OFDM buckets. It depends on `ath_node`, TID/aggregation state, RX status filled earlier in the stack, and mac80211 station lookup. Risks are minor but real: live TID state is read under TXQ lock while per-sta RX counters are updated under RCU only, so outputs are diagnostic snapshots rather than strict-consistency reports.
