# Research: sources/bpf-next/include/linux/dma/dw.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/dw.h`
Purpose: platform integration header for the Synopsys DesignWare DMA controller core.

Important symbols: opaque `struct dw_dma`, `struct dw_dma_chip`, and exported probe/remove entry points for both DW DMAC and Intel `idma32` variants, with `CONFIG_DW_DMAC_CORE` stubs. Dependencies include clocks, device model, DMAEngine, and platform data from `linux/platform_data/dma-dw.h`.

Integration role: platform drivers fill `dw_dma_chip` (device, IRQ, regs, clock, pdata) and hand it to the core probe/remove functions. Risks are classic glue-layer ones: all hardware resources must be set up before probe, and the disabled-config stubs return `-ENODEV` or no-op.

Study notes: the header is more about embedding the common core into platform wrappers than about DMA programming itself.
