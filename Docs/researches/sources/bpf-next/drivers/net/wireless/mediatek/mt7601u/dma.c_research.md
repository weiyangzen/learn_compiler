# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/dma.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/dma.c`
- Purpose: USB DMA/URB engine for `mt7601u`, including RX aggregation parsing, page-backed RX reuse, TX queueing by USB endpoint, and tasklet-based completion handling.
- Important symbols/integration: `mt7601u_rx_skb_from_seg`, `mt7601u_rx_process_entry`, `mt7601u_complete_rx`, `mt7601u_rx_tasklet`, `mt7601u_dma_submit_tx`, `mt7601u_dma_enqueue_tx`, `mt7601u_dma_init/cleanup`; depends on `dma.h`, `mac.c` RX parsing, USB bulk URBs, and tasklets. Risks/study notes: RX parsing trusts DMA/FCE layout heavily, tasklets coordinate with queue indices under spinlocks, and endpoint mapping is hardcoded with TODOs for management traffic.
