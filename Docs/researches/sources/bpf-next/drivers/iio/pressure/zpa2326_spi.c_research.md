# Research: sources/bpf-next/drivers/iio/pressure/zpa2326_spi.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/zpa2326_spi.c`
- Purpose: SPI frontend for ZPA2326 using regmap.
- Key symbols: `zpa2326_regmap_spi_config` with read and auto-increment flag bits, SPI mode enforcement to `SPI_MODE_3`, 1 MHz speed cap, and shared-core probe/remove calls.
- Dependencies/integration: unlike I2C, expected hardware ID is the fixed `ZPA2326_DEVICE_ID`.
- Risks/study notes: this frontend explicitly corrects DT misconfiguration by forcing mode and speed before probing the shared core.
