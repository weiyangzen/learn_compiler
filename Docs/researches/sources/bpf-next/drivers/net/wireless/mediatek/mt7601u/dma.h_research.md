# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/dma.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/dma.h`
- Purpose: `mt7601u` DMA descriptor definitions and helpers for wrapping SKBs into device TX DMA format.
- Important symbols/integration: TX/RX descriptor masks, `enum mt76_msg_port`, `enum mt76_info_type`, `enum mt76_qsel`, `enum mt76_evt_type`, and inline helpers `mt7601u_dma_skb_wrap()` / `mt7601u_dma_skb_wrap_pkt()`. Risks/study notes: the inline wrappers encode transport ABI directly; padding and trailing zero requirements are part of the on-wire format.
