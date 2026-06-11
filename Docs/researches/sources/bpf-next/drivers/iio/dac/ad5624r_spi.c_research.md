# Research: sources/bpf-next/drivers/iio/dac/ad5624r_spi.c

Source group: `group-001942-d9fe0c25dde2`
Grouped report: `Docs/researches/groups/group-001942-d9fe0c25dde2_research.md`

## `sources/bpf-next/drivers/iio/dac/ad5624r_spi.c`
- SPI IIO driver for the AD5624R/AD5644R/AD5664R family; it packs 24-bit command frames, exposes `raw` writes plus `scale`, and implements per-channel powerdown sysfs.
- Important pieces are `ad5624r_spi_write()`, `ad5624r_write_raw()`, `ad5624r_ext_info`, the channel macros with per-resolution `shift`, and `ad5624r_chip_info_tbl` mapping device IDs to channels and internal reference values.
- Dependencies are SPI, IIO, regulators `vref` or legacy `vcc`, and `ad5624r.h`; visible risk is a probe-order bug: `st->vref_mv` is computed from `st->chip_info->int_vref_mv` before `st->chip_info` is assigned.
