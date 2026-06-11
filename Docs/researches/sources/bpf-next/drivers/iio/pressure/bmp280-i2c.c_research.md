# Research: sources/bpf-next/drivers/iio/pressure/bmp280-i2c.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/bmp280-i2c.c`
Purpose: I2C frontend for the BMP/BME family core. Important symbols/config: `bmp280_i2c_probe()` fetches `chip_info` from OF/device-match data, builds a regmap with that chip’s config, and forwards `id->name` plus `client->irq` into `bmp280_common_probe()`. Integration role: the OF/I2C tables are the selector that maps one transport driver to six chip-info variants and their shared core behavior. Risks/study notes: correctness depends on match data and ID table staying aligned; the wrapper itself has almost no policy beyond regmap allocation.
