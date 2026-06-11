# Research: sources/bpf-next/drivers/iio/magnetometer/rm3100-spi.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/rm3100-spi.c`
- Purpose: SPI transport wrapper for RM3100 core.
- Important symbols/config: SPI regmap with `read_flag_mask = 0x80`, explicit `SPI_MODE_0` and `1MHz` limit, forwards `spi->irq` to common probe. Dependencies/integration: shared RM3100 core and OF match. Risks/study notes: transport enforces conservative bus settings because device max data rate is limited.
