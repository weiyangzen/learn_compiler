# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mac.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mac.c`
- Purpose: implements common connac-family runtime helpers: PPE threshold generation, PM wake/queue/dequeue, TXP build/unmap, TX queue init, TXWI writing, TX status parsing, HE radiotap decode, reverse header translation, RX rate decode, aggregation kick-off, and token cleanup.
- Important symbols: `mt76_connac_write_hw_txp()` formats DMA buffer pointers for hardware TXP; `mt76_connac2_mac_write_txwi()` is the core shared TXWI builder for 802.3/802.11; `mt76_connac2_mac_fill_txs()` and `mt76_connac2_mac_add_txs_skb()` interpret TXS into rate/stats/ACK feedback.
- RX/monitor path: `mt76_connac2_mac_decode_he_radiotap()` and friends translate PRXV/CRXV vectors into radiotap; `mt76_connac2_reverse_frag0_hdr_trans()` reconstructs 802.11 headers for mesh RX when hardware leaves 802.3 form.
- PM/token role: `mt76_connac_pm_wake()`, `mt76_connac_power_save_sched()`, and `mt76_connac2_tx_token_put()` are shared infrastructure directly used by MT7615 PCI/SDIO code.
- Risks: this file centralizes descriptor interpretation across multiple chips; branches on `is_connac2()`, `is_mt7663()`, `is_mt7915()`, and bus type mean subtle family regressions are easy if one layout assumption changes.
- Study notes: for MT7615-family study, focus on `mt76_connac_pm_*`, `mt76_connac_write_hw_txp()`, `mt76_connac2_mac_write_txwi()`, and TXS/RX-rate decode paths that the transport-specific files call.
