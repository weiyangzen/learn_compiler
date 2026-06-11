# Research: sources/bpf-next/drivers/iio/accel/bma220_spi.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/bma220_spi.c`
- SPI-specific BMA220 frontend.
- Important configuration: straightforward `devm_regmap_init_spi()` with the exported SPI regmap config; includes ACPI, OF, and SPI match tables.
- Integration role: thin wrapper that only instantiates regmap and calls `bma220_common_probe()`, while also reusing shared PM ops.
- Study note: unlike I2C, no watchdog setup occurs here.
