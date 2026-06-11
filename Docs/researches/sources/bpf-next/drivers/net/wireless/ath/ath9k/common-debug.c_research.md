# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-debug.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-debug.c`
Implements reusable debugfs/statistics helpers shared by ath9k-family code: EEPROM dumps, RX error counters, and PHY error reporting. Important symbols are `ath9k_cmn_debug_modal_eeprom`, `ath9k_cmn_debug_base_eeprom`, `ath9k_cmn_debug_stat_rx`, `ath9k_cmn_debug_recv`, and `ath9k_cmn_debug_phy_err`; each uses simple read-only debugfs file ops. It depends on EEPROM dump callbacks, `ath_rx_stats`, and debugfs buffer utilities, and is consumed by `debug.c` during driver debugfs initialization. Risks are mostly operational: fixed buffer sizes may truncate output, and stats are cumulative with no locking here, so readers should expect relaxed consistency.
