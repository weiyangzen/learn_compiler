# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/tx.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/tx.c`
Handles wl18xx TX completion decoding and firmware-rate translation. `wl18xx_tx_immediate_complete()` walks the firmware’s released-descriptor ring from `wl18xx_fw_status_priv`, updates per-link last-rate fields, and hands completions to `wl18xx_tx_complete_packet()`, which sets ACK/MCS/SGI/40 MHz status, strips private/TKIP headroom, queues the skb back to mac80211, and frees the TX ID. Dependencies include wlcore link bookkeeping, mac80211 TX status structures, firmware status private layout, and constants from `tx.h`. Risks/study notes: descriptor ID validation is defensive but completion data is still firmware-trusted; MCS index adjustment depends on channel width and special SGI encodings.
