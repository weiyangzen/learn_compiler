# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mac.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mac.h`
Purpose: shared MAC-format header for TX status, VIF/STA private structs, RXWI/TXWI layout, RXINFO bitfields, and MAC helper prototypes. Important symbols: `struct mt76x02_tx_status`, `struct mt76x02_vif`, `struct mt76x02_sta`, `struct mt76x02_rxwi`, `struct mt76x02_txwi`, and `mt76x02_wait_for_mac`. Dependencies/integration: used across MMIO, USB, MCU, TX/RX, and family drivers; the struct layouts are hardware-facing. Risks/study notes: packed/aligned layout is ABI-critical, packet ID bit assignments (`MT_PKTID_RATE`, `MT_PKTID_AC`) are reused in status fixups, and `mt76x02_wait_for_mac` depends on the bus read callback and removal state.
