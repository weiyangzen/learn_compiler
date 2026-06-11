# Research: sources/bpf-next/drivers/iio/imu/bmi323/bmi323_spi.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi323/bmi323_spi.c`
- Purpose: SPI transport glue for BMI323, wrapping the device-specific read/write framing in a regmap bus.
- Important symbols: `bmi323_regmap_spi_read()` uses `spi_write_then_read()`, while `bmi323_regmap_spi_write()` rewrites the outgoing buffer so the first byte becomes a dummy/pad byte and the register address is shifted into the transmitted stream. `bmi323_spi_regmap_config` declares `pad_bits = 8` and `read_flag_mask = BIT(7)`.
- Dependencies/integration: exports only the bus-specific `probe`; all functional behavior stays in `bmi323_core_probe()` and shared PM ops.
- Risks/study notes: `bmi323_regmap_spi_write()` mutates the provided data buffer in place, which is intentional for this regmap callback style but is the transport-specific subtlety to remember when auditing.
