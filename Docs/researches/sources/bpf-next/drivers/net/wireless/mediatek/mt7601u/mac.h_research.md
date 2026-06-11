# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mac.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/mac.h`
- Purpose: MT7601U MAC ABI structs and bitfields for RXWI/TXWI and TX status decoding.
- Important symbols/integration: `struct mt76_tx_status`, `struct mt7601u_rxwi`, `struct mt76_txwi`, RXINFO/RXWI/TXWI masks, PHY mode enums, and exported helper prototypes. Risks/study notes: layout/packing are hardware ABI critical; parser code in `dma.c` and `mac.c` depends on these exact definitions.
