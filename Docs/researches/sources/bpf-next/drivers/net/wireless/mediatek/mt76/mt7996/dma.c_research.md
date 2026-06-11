# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/dma.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/dma.c`
Purpose: MT7996 DMA subsystem setup/reset covering queue topology, WED/NPU/RRO variants, interrupt mapping, prefetch configuration, and DMA start/stop.

Important symbols/configuration: `mt7996_dma_config()` maps logical RX/TX/MCU queues to interrupt bits and hardware ring IDs by chip variant; `mt7996_dma_prefetch()` programs ring SRAM windows; `mt7996_dma_init()` allocates all queues with substantial branching for hif2, WED, WA presence, HWRRO, NPU, and band layout; `mt7996_dma_reset()` does a full queue cleanup/reset/restart.

Dependencies/integration: depends on mt76 DMA helpers, WED/NPU infrastructure, chip-variant helpers, and later MAC/MCU code that assumes these queue IDs/rings exist.

Risks/study notes: this is a high-complexity file with many variant branches. Queue topology changes significantly across MT7996/7992/7990, single vs dual PCIe, WA presence, WED, HWRRO, and NPU, so tracing one concrete deployment path is essential.
