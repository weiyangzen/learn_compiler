# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_dma.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_dma.h`
Purpose: shared DMA/FCE message format and queue sizing definitions for mt76x02. Important symbols: TX/RX descriptor bitfields (`MT_TXD_INFO_*`, `MT_RX_FCE_INFO_*`), MCU message header bits, `MT_RX_HEADROOM`, `MT76X02_RX_RING_SIZE`, and `mt76x02_wait_for_wpdma`. Dependencies/integration: used by TX/RX preparation, MCU transport, MMIO DMA setup, and USB framing helpers. Risks/study notes: these bitfield definitions are effectively hardware ABI; mistakes here corrupt framing, queue ownership, or MCU command parsing.
