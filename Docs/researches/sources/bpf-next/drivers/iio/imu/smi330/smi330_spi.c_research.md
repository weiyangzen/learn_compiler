# Research: sources/bpf-next/drivers/iio/imu/smi330/smi330_spi.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/smi330/smi330_spi.c`
Purpose: SPI transport adapter for SMI330. It provides a regmap SPI bus where reads prepend a pad byte and set `read_flag_mask = 0x80`, then hands off to `smi330_core_probe()`. Study note: this file is intentionally thin; all sensor semantics live in the core.
