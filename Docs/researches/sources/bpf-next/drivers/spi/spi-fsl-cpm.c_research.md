# Research: sources/bpf-next/drivers/spi/spi-fsl-cpm.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-cpm.c`
- Purpose: CPM/QE buffer-descriptor transport support for Freescale SPI controllers, exported as reusable helpers for the main Freescale SPI driver.
- Important symbols: `fsl_spi_cpm_bufs()` maps transfer buffers to DMA, substitutes dummy TX/RX buffers, and starts BD-based transfer; `fsl_spi_cpm_irq()` advances chunked transfers; `fsl_spi_cpm_init()` allocates parameter RAM, buffer descriptors, and dummy DMA buffers.
- Dependencies: CPM/QE APIs, MURAM allocation, DMA mapping, shared `struct mpc8xxx_spi`.
- Integration role: optional CPM-mode backend called by `spi-fsl-spi.c` when controller flags indicate CPM/QE transport instead of CPU FIFO mode.
- Risks: 16-bit TX buffers are copied into temporary little-endian storage before DMA; callers must later unmap and, for RX, byte-swap 16-bit results back. Transfer chunk size is limited to `SPI_MRBLR` (`PAGE_SIZE`).
- Study notes: dummy RX buffer is globally shared with refcounting, which avoids per-controller allocation but makes lifetime management non-local.
