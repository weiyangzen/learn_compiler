# Research: sources/bpf-next/drivers/spi/spi-oc-tiny.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-oc-tiny.c`
- Purpose: simple OpenCores “tiny SPI” master implemented on top of `spi_bitbang`, with optional interrupt-driven byte transfers and a polling fallback.
- Important symbols/config: `struct tiny_spi`, register offsets `TINY_SPI_*`, status bits `TINY_SPI_STATUS_TXE/TXR`, `tiny_spi_baud()`, `tiny_spi_txrx_bufs()`, and OF properties `clock-frequency` and `baud-width`.
- Dependencies/integration: integrates through `spi_bitbang`; uses platform resources, optional IRQ, platform data or OF config, and exposes mode bits `SPI_CPOL | SPI_CPHA | SPI_CS_HIGH`.
- Risks: polling helpers `tiny_spi_wait_txr()`/`tiny_spi_wait_txe()` busy-loop with no timeout. Only 8-bit byte-stream transfers are visible here. Interrupt and PIO paths have subtly different RX register usage (`TXDATA` during pipeline, `RXDATA` for last byte), so debugging should compare both paths carefully.
- Study notes: the whole driver centers on `tiny_spi_txrx_bufs()`. Start there, then compare `tiny_spi_irq()` to understand how the two-byte pipeline works.
