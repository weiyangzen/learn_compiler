# Research: sources/bpf-next/drivers/iio/imu/bmi270/bmi270_spi.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi270/bmi270_spi.c`
Purpose: SPI frontend for BMI260/BMI270 with a custom regmap bus to handle the device’s dummy-byte-on-read behavior. Important symbols are `bmi270_regmap_spi_read()`, `bmi270_regmap_spi_write()`, `bmi270_regmap_bus`, and the SPI regmap config with `pad_bits = 8` and `read_flag_mask = BIT(7)`. Integration role: hides SPI framing quirks from the core by presenting a normal regmap API. Risks/study notes: the write helper mutates the provided buffer in place to strip the pad byte, so correctness depends on regmap’s caller-owned temporary buffer behavior.
