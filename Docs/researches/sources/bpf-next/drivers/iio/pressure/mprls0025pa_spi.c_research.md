# Research: sources/bpf-next/drivers/iio/pressure/mprls0025pa_spi.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa_spi.c`
- Purpose: SPI transport frontend for Honeywell MPR sensors.
- Key symbols: `mpr_spi_xfer()` uses two SPI transfers, the first being a dummy delay-only transfer to satisfy datasheet `tHDSS` timing before the first clock edge.
- Dependencies/integration: same shared core as I2C; read and write both map to the same SPI full-duplex helper.
- Risks/study notes: frontend relies on `spi_sync_transfer()` semantics for the no-data delay phase; this file is where SPI-specific timing compliance is encoded.
