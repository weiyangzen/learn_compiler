# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/dma.h

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/dma.h`
Purpose: DMA register map, ring metadata types, and transport API surface for `b43legacy`.  
Important symbols/configuration: DMA IRQ masks, DMA32 register/descriptor bitfields, ring sizing/frame offset constants, `enum b43legacy_dmatype`, `struct b43legacy_dmadesc_meta`, `struct b43legacy_dmaring`, MMIO read/write helpers, and stubbed inline fallbacks when DMA support is absent.  
Dependencies/integration: used by `dma.c`, interrupt handling in `main.c`, and generic device state in `b43legacy.h`; constants here define hardware-facing descriptor semantics.  
Risks/study notes: descriptor/ring constants are effectively ABI with the device; compile-time stubs mean callers can unconditionally invoke DMA APIs but must respect runtime `b43legacy_using_pio()`.
