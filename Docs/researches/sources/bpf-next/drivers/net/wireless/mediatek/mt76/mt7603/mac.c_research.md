# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mac.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mac.c`
Purpose: MT7603 MAC datapath/control implementation. It handles WTBL programming, RX descriptor decoding, TXWI construction, TX status parsing, airtime polling, PS/SMPS state, aggregation setup, watchdog/reset logic, EDCCA/sensitivity tuning, and the periodic MAC work loop.

Important symbols/configuration: `mt7603_mac_fill_rx`, `mt7603_mac_write_txwi`, `mt7603_fill_txs`, `mt7603_mac_add_txs`, `mt7603_wtbl_*`, `mt7603_mac_watchdog_reset`, `mt7603_mac_work`, `mt7603_edcca_check`, `mt7603_false_cca_check`. Dependencies: generic `mt76` TX status and RX aggregation APIs, MT7603 descriptor/register definitions, mac80211 station/airtime helpers.

Risks/study notes: this is the highest-risk file because it mixes hardware descriptor ABI, queue/reset sequencing, and adaptive RF behavior. The watchdog/reset path disables queues/NAPI/tasklets, tears down DMA state, conditionally resets PSE, and restarts scheduling; race analysis should focus here, along with RX parser bounds checks and rate-set/TSF-based TXS reconstruction.
