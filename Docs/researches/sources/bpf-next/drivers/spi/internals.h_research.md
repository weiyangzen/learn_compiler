# Research: sources/bpf-next/drivers/spi/internals.h

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/internals.h`
- Purpose: private SPI core helpers meant only for `spi.c` and `spi-mem.c`.
- Important symbols: `spi_flush_queue()`, DMA mapping helpers `spi_map_buf()` / `spi_unmap_buf()`, and `spi_xfer_is_dma_mapped()`.
- Dependencies: SPI core types, scatterlist, DMA direction, and `CONFIG_HAS_DMA`.
- Integration role: small shared internal contract for DMA-aware SPI core code; not part of public SPI headers.
- Risks: callers must respect the “internal only” intent; `spi_xfer_is_dma_mapped()` depends on `ctlr->can_dma()` plus transfer SG mapping flags, so false assumptions about DMA readiness can break paths.
- Study notes: the non-DMA stubs intentionally fail with `-EINVAL`, making compile-time DMA absence explicit at runtime.
