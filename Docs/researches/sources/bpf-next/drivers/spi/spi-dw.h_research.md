# Research: sources/bpf-next/drivers/spi/spi-dw.h

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-dw.h`
- Purpose: shared DW SPI core header defining register map, bitfields, controller state, DMA ops contract, and inline MMIO helpers.
- Important symbols: `struct dw_spi` is the central runtime object; `struct dw_spi_dma_ops` is the pluggable DMA interface; helpers like `dw_spi_enable_chip()`, `dw_spi_reset_chip()`, and version/IP macros encapsulate low-level behavior.
- Dependencies: SPI core, scatterlists, completion/debugfs infrastructure, DMA types when enabled.
- Integration role: common ABI between DW core implementation and its MMIO/PCI/DMA frontends.
- Risks: `reg_io_width` affects `dw_read_io_reg()` / `dw_write_io_reg()` only, while many helpers use raw 32-bit accesses; callers must know which registers need width-aware access. `n_bytes` and FIFO-related fields drive DMA width and threshold decisions.
- Study notes: the capability bits `DW_SPI_CAP_CS_OVERRIDE` and `DW_SPI_CAP_DFS32`, plus `ip`/`ver`, are the main feature switches visible from this subset.
