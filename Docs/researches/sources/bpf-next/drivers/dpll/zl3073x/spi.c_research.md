# Research: sources/bpf-next/drivers/dpll/zl3073x/spi.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/spi.c`
Purpose: SPI transport probe wrapper mirroring the I2C variant. Important symbols/config: `zl3073x_spi_probe()`, `devm_regmap_init_spi()`, SPI and OF match tables, `module_spi_driver()`. Integration/risk: same architecture as `i2c.c`; risk is minimal beyond bus/regmap setup and correct device matching.
