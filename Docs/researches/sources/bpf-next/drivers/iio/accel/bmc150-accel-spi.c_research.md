# Research: sources/bpf-next/drivers/iio/accel/bmc150-accel-spi.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmc150-accel-spi.c`
SPI transport wrapper for the same BMC150 core. Important symbols are `bmc150_accel_probe/remove`, SPI/ACPI ID tables, and `devm_regmap_init_spi()` using shared `bmc150_regmap_conf`. Dependencies are minimal: SPI core, regmap SPI, and the exported core probe/remove/PM symbols from `bmc150-accel.h`. Integration role: always reports `block_supported = true`, so SPI devices get the FIFO-capable core path. Risks/study notes: chip naming/type still comes from SPI IDs when present, but the actual chip is ultimately validated by core chip-ID read.
