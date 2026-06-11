# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_txrx.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_txrx.c`
Purpose: common TX/RX fast-path glue between mac80211 and shared MAC formatting/parsing. Important symbols: `mt76x02_tx`, `mt76x02_queue_rx_skb`, `mt76x02_tx_prepare_skb`, `mt76x02_tx_status_data`, `mt76x02_tx_get_max_txpwr_adj`, `mt76x02_tx_get_txpwr_adj`. Dependencies/integration: called from bus-specific driver ops for queueing frames, stripping RXWI, encoding TX power adjustments, and reporting TX status. Risks/study notes: packet-id fallback embeds rate/AC bits for skb-less status, TX power adjustment math mixes SAR, target power, and per-rate limits, and USB/MMIO differences are handled by separate prepare functions.
