# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/data_rx.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_rx.c`
- Purpose: converts firmware RX indications into mac80211 receive status and hands frames upward.
- Important symbols: `wfx_rx_cb()`, `wfx_rx_handle_ba()`, mapping of `arg->rxed_rate` to `rx_status`, RSSI conversion, firmware-decrypted flag handling, and offloaded BA negotiation callbacks.
- Integration/risk/study notes: integration is with `hif_rx.c` for indication dispatch and `mac80211` for final delivery. Risks are fixed assumption of 2.4 GHz, rate-index translation errors, and dropping BA action frames after side effects. Good study point for firmware/mac80211 division of labor.
