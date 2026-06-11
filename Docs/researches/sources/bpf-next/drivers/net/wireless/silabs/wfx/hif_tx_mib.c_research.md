# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_tx_mib.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_tx_mib.c`
- Purpose: typed wrappers around `READ_MIB`/`WRITE_MIB` for operational settings, counters, filters, retry policies, power, keepalive, and protection features.
- Important symbols: `wfx_hif_set_output_power()`, `wfx_hif_get_counters_table()`, `wfx_hif_set_template_frame()`, `wfx_hif_set_tx_rate_retry_policy()`, `wfx_hif_set_uapsd_info()`, and many one-MIB-per-helper setters.
- Integration/risk/study notes: this file is the firmware-configuration facade consumed by `sta.c`, `scan.c`, `debug.c`, and `data_tx.c`. Risks are version-conditional MIB selection, flex-array sizing, unit conversions (dBm x10, RSSI to RCPI), and silent assumptions about firmware defaults.
