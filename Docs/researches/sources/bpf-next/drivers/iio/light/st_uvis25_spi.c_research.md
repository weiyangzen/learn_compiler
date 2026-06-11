# Research: sources/bpf-next/drivers/iio/light/st_uvis25_spi.c

Source group: `group-001955-b0c4758ff2d3`
Grouped report: `Docs/researches/groups/group-001955-b0c4758ff2d3_research.md`

## `sources/bpf-next/drivers/iio/light/st_uvis25_spi.c`
- Purpose: Thin SPI transport wrapper for the UVIS25 core.
- Important symbols/config: `st_uvis25_spi_regmap_config` uses SPI-specific read and auto-increment flags (`UVIS25_SENSORS_SPI_READ`, `UVIS25_SPI_AUTO_INCREMENT`); probe mirrors the I2C wrapper by creating a regmap and calling `st_uvis25_probe()`.
- Dependencies/integration/risks: integrates the common core with SPI IDs and OF match `st,uvis25`; main study point is the bus-specific command bit layout rather than any additional sensor logic.
