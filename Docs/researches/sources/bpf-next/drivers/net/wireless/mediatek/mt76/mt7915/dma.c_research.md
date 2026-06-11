# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/dma.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/dma.c`
Purpose: DMA ring topology, queue allocation, WED integration, start/stop/reset, and NAPI TX cleanup for mt7915-class devices.

Important symbols/configuration: `mt7915_dma_config()` maps abstract RX/TX/MCU queues to concrete ring IDs and interrupt bits, with distinct layouts for MT7915 vs MT7916/MT798x and WED vs non-WED; `mt7915_dma_prefetch()` programs prefetch SRAM boundaries; `mt7915_dma_disable/start/enable()` control WFDMA engines, interrupts, and reset bits across one or two HIFs; `mt7915_dma_init()` allocates all TX/MCU/RX rings, including WED-special TX free queues; `mt7915_dma_reset()` flushes queues/tokens and rebuilds DMA without full reallocation.

Dependencies: mt76 DMA core, connac queue helpers, WED APIs, device-type predicates, and IRQ enable/disable hooks.

Integration role: transport core for PCIe/SoC variants; almost every recovery/startup path depends on these queue definitions and DMA lifecycle routines.

Risks: queue mapping is highly silicon- and topology-specific; WED branches alter ring bases, interrupt masks, queue flags, and token sizing; reset ordering must preserve queues associated with WED TX-free paths.

Study notes: follow `dma_config -> dma_init -> dma_enable/start`; the macros `RXQ_CONFIG/TXQ_CONFIG/MCUQ_CONFIG` encode the queue-routing matrix compactly.
