# Research: sources/bpf-next/drivers/iio/accel/adxl380.h

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl380.h`
- Shared interface for the ADXL318/319/380/382 family.
- Important symbols: `enum adxl380_odr`, `struct adxl380_chip_info`, exported chip descriptors for all four variants, `adxl380_probe()`, and `adxl380_readable_noinc_reg()`.
- Integration role: bus frontends select the appropriate chip descriptor and pass it into the common probe; the chip descriptor also decides which `iio_info` table is exposed.
- Study note: this header is effectively the variant ABI for the family; differences are data-driven rather than split into separate core files.
