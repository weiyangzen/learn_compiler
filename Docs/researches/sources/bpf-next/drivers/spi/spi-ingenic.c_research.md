# Research: sources/bpf-next/drivers/spi/spi-ingenic.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-ingenic.c`
- Purpose: Ingenic SoC SPI host driver with regmap-based MMIO, optional DMA, and SoC-specific frame-length field layouts.
- Important symbols/config: `struct jz_soc_info` defines BPW mask, frame-length field, endianness capability, max speed, and native CS count. `spi_ingenic_prepare_transfer()` programs divisor and frame length; `spi_ingenic_transfer_one()` chooses DMA vs synchronous typed PIO loops (`spi_ingenic_tx8/16/32`); `spi_ingenic_prepare_message()` encodes mode/bit order/CS polarity.
- Dependencies/integration: uses `regmap`, `regmap_field`, common SPI DMA mapping (`spi_xfer_is_dma_mapped()`), DT match data, and an internal header for shared definitions.
- Risks: DMA assumes both TX and RX channels exist and uses RX completion to finalize the transfer; `max_dma_len` is fixed to FIFO size even though `can_dma()` also consults DMA caps; CS handling waits for `END` on deassert, which can expose latency on bad hardware states.
- Study notes: compact example of using `regmap_field` to hide SoC register layout differences while keeping one driver body.
