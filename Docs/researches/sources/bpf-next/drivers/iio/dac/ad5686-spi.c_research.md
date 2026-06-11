# Research: sources/bpf-next/drivers/iio/dac/ad5686-spi.c

Source group: `group-001942-d9fe0c25dde2`
Grouped report: `Docs/researches/groups/group-001942-d9fe0c25dde2_research.md`

## `sources/bpf-next/drivers/iio/dac/ad5686-spi.c`
- SPI bus front-end for the broad AD5686-family core; it chooses one of several frame formats depending on `regmap_type` and forwards generic probe work to `ad5686_probe()`.
- Key functions are `ad5686_spi_write()`, `ad5686_spi_read()`, and `ad5686_spi_probe()`; the write/read path switches among `AD5310_REGMAP`, `AD5683_REGMAP`, and `AD5686_REGMAP`.
- Integration depends on `ad5686.h`/`ad5686.c` plus SPI; study note: `AD5310_REGMAP` explicitly has no SPI readback support, so shared `read_raw()` can return `-ENOTSUPP` for those parts.
