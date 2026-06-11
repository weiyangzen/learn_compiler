# Research: sources/bpf-next/drivers/dma/dw/regs.h

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/dw/regs.h`
- Purpose: register map and core data structures for Synopsys DesignWare AHB DMA (`dw_dmac`) and iDMA32 variants; this is the ABI-facing hardware contract layer for channel/device code.
- Important symbols: `struct dw_dma_regs`, `struct dw_dma_chan_regs`, `struct dw_dma_chan`, `struct dw_dma`, `struct dw_lli`, `struct dw_desc`; many `DWC_*`/`DW_*` bitfield macros encode CTL/CFG/LLP/DWC_PARAMS/DW_PARAMS semantics.
- Dependencies/integration: uses dmaengine types, Linux MMIO helpers, `hi_lo_readq/hi_lo_writeq` for 64-bit non-atomic register access, and `internal.h` for platform-private definitions such as channel count and slave config types. `channel_readl()/dma_readl()` abstract per-channel vs global MMIO.
- Risks/study notes: `DW_REG(name)` deliberately pads register layout, so any consumer must preserve this exact structure packing. iDMA32 has subtly different field widths (`IDMA32C_*` vs `DWC_*`), so shared code must route through function pointers in `struct dw_dma` instead of assuming one format.
