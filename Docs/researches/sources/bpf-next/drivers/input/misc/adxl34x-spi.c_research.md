# Research: sources/bpf-next/drivers/input/misc/adxl34x-spi.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/adxl34x-spi.c`
- Purpose: SPI transport wrapper for the ADXL345/346 core.
- Important symbols: SPI command macros, `adxl34x_spi_bops`, speed guards `MAX_SPI_FREQ_HZ` and `MAX_FREQ_NO_FIFODELAY`.
- Dependencies: SPI core and shared core in `adxl34x.c`.
- Integration role: enforces bus speed limits, decides whether FIFO pop delay compensation is needed, then calls `adxl34x_probe()`.
- Risks: FIFO timing behavior depends on `spi->max_speed_hz`; higher-speed setups rely on the common core’s delay path being correct.
- Study notes: `spi_write_then_read()` is used for multibyte sample fetches; single-register reads use `spi_w8r8()`.
