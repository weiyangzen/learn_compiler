# Research: sources/bpf-next/drivers/iio/adc/ad7606_spi.c

Source group: `group-001928-34a48ab8b7ae`
Grouped report: `Docs/researches/groups/group-001928-34a48ab8b7ae_research.md`

## `sources/bpf-next/drivers/iio/adc/ad7606_spi.c`
- Purpose: SPI frontend for the AD7606 core, including normal SPI reads, register I/O for software-mode parts, and SPI-offload DMA streaming.
- Important symbols: bus-specific `read_block` implementations for 16-, 14-, and 18-bit transfer widths; `ad7606_spi_reg_read/write()`; command encoders `ad7616_spi_rd_wr_cmd()` and `ad7606b_spi_rd_wr_cmd()`; offload setup in `ad7606_spi_offload_probe()`.
- Integration role: packages each chip as `ad7606_bus_info { chip_info, bops }`, then hands off to `ad7606_probe()`. Offload mode replaces the normal triggered buffer with DMAengine-backed streaming and constrains scan masks to all channels.
- Dependencies: SPI core, SPI offload consumer/provider APIs, DMAengine-backed IIO buffers, dt-binding trigger event IDs, and the core header.
- Visible risks: offload support is advertised for all SPI variants, but the core later assumes `sw_setup_cb` exists when `offload_en` is set; this frontend only provides `sw_mode_config` for parts with register-configurable single-DOUT behavior.
- Study notes: offload mode changes endianness/storage assumptions through `offload_storagebits`; sample extraction logic remains centralized in the core.
