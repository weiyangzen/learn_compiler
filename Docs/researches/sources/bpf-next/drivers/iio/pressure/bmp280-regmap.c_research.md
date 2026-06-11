# Research: sources/bpf-next/drivers/iio/pressure/bmp280-regmap.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/bmp280-regmap.c`
Purpose: exported regmap policy definitions for BMP180/BMP280/BME280/BMP380/BMP580. Important symbols/config: per-family `*_is_writeable_reg()` and `*_is_volatile_reg()` functions determine cacheability and legal writes; exported `bmp*_regmap_config` objects are consumed by both I2C and SPI wrappers. Integration role: this isolates register-cache semantics from the much larger logic in `bmp280-core.c`. Risks/study notes: stale or over-broad volatility/writeability masks can silently break compensation or PM behavior, so this file is a key review point when adding registers or new silicon support.
