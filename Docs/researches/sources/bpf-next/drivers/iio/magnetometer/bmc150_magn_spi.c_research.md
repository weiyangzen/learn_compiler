# Research: sources/bpf-next/drivers/iio/magnetometer/bmc150_magn_spi.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn_spi.c`
- Purpose: thin SPI frontend for the same BMC150 shared core.
- Important symbols/config: `devm_regmap_init_spi()`, SPI ID lookup, forwarding probe/remove to shared core. Dependencies/integration: shared core plus SPI regmap. Risks/study notes: no explicit SPI mode/speed setup here, so defaults must already suit the device/bus controller configuration.
