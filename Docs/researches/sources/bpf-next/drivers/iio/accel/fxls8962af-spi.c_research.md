# Research: sources/bpf-next/drivers/iio/accel/fxls8962af-spi.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/fxls8962af-spi.c`
SPI transport wrapper for the FXLS8962AF core. It differs from the I2C file only in transport binding: `devm_regmap_init_spi()`, SPI ID table, and SPI OF table. Dependencies are SPI regmap and the shared core exports. Integration role: lets the common core reuse almost all logic across bus types, with SPI-specific register padding handled by `fxls8962af_spi_regmap_conf`. Study note: visible SPI ID coverage is narrower than the core chip table.
