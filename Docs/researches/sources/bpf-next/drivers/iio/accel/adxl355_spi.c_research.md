# Research: sources/bpf-next/drivers/iio/accel/adxl355_spi.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl355_spi.c`
- Purpose: SPI transport wrapper for ADXL355/ADXL359.
- Important symbols/configuration: SPI `regmap_config` with 7-bit register address + pad bit layout and `BIT(0)` read flag, plus SPI/OF match tables and `adxl355_spi_probe()`.
- Dependencies/integration: gets chip metadata from firmware/device table match, creates regmap, and calls `adxl355_core_probe()`.
- Risks/study notes: SPI framing is chip-specific here (`reg_bits = 7`, `pad_bits = 1`); any regmap mismatch would break all higher-level core behavior, so this file is the protocol-critical wrapper.
