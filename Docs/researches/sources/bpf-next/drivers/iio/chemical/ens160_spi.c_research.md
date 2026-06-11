# Research: sources/bpf-next/drivers/iio/chemical/ens160_spi.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/ens160_spi.c`
Thin SPI wrapper around the ENS160 core using a regmap with `reg_shift = -1` and `read_flag_mask = BIT(0)`. It mirrors the I2C wrapper but adapts the bus protocol details. Integration role is again transport-only, with the SPI regmap configuration being the only substantive detail.
