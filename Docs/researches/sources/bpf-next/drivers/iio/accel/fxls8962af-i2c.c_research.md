# Research: sources/bpf-next/drivers/iio/accel/fxls8962af-i2c.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/fxls8962af-i2c.c`
I2C transport wrapper for the FXLS8962AF core. It instantiates an I2C regmap with `fxls8962af_i2c_regmap_conf`, forwards probe to `fxls8962af_core_probe()`, and provides I2C/OF match tables for a subset of supported parts. Dependencies are the shared header and regmap I2C. Integration role: exposes the core on I2C with PM ops from the shared core. Study note: the ID table includes `fxls8967af` and `fxls8974cf`, while the OF table shown only lists `fxls8962af` and `fxls8964af`.
