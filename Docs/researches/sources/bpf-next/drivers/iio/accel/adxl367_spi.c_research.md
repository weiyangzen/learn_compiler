# Research: sources/bpf-next/drivers/iio/accel/adxl367_spi.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl367_spi.c`
- SPI transport wrapper for ADXL367 with a custom regmap bus.
- Important symbols: command bytes `0x0A/0x0B/0x0D`, `struct adxl367_spi_state` prebuilds three `spi_message` templates (reg write, reg read, FIFO read), and DMA-sensitive command buffers are cache-line aligned where needed.
- Integration role: regmap accesses route through `adxl367_read()`/`adxl367_write()`, FIFO streaming routes through `adxl367_read_fifo()`, and `adxl367_spi_probe()` wires that into the common `adxl367_probe()`.
- Risks/study notes: the transport mutates shared `spi_transfer` descriptors on each call, so correctness relies on serialized access from the higher layers/regmap; this file is optimized for low per-transfer setup cost, which matters for buffered FIFO reads.
