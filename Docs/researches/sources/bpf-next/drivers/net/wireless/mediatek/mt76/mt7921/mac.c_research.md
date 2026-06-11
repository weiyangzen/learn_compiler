# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mac.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mac.c`
- Purpose: RX/TX datapath helpers, TX status/free processing, station airtime polling, reset/coredump work, and USB/SDIO TX preparation/completion logic.
- Important symbols: `mt7921_mac_wtbl_update()`, `mt7921_mac_fill_rx()`, `mt7921_mac_add_txs()`, `mt7921_mac_tx_free()`, `mt7921_rx_check()`, `mt7921_queue_rx_skb()`, `mt7921_mac_reset_work()`, `mt7921_usb_sdio_tx_prepare_skb()`.
- Dependencies: connac2 RX/TX descriptor helpers, DMA/token APIs, mac80211 rate/radiotap integration, coredump queueing, and common PM/reset helpers.
- Integration role: core fast path for interpreting hardware RXDs/TXS, keeping per-station airtime/accounting coherent, and translating transport-specific completion events into mt76/mac80211 semantics.
- Risks: RX parser is descriptor-layout-sensitive and exits on many malformed conditions; airtime counter handling depends on WTBL clear-on-overflow behavior; coredump accumulation uses fixed maximum buffer and silently drops overflowed fragments.
- Study notes: read three clusters separately: WTBL/airtime polling, RX descriptor parsing, and TX free/status handling. Those are the main correctness-critical paths.
