# Research: sources/bpf-next/drivers/iio/accel/adxl355.h

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl355.h`
- Purpose: shared header for ADXL355/ADXL359 support.
- Important symbols/configuration: `enum adxl355_device_type`, `struct adxl355_fractional_type`, `struct adxl355_chip_info`, exported regmap access tables, exported `adxl35x_chip_info[]`, and `adxl355_core_probe()`.
- Dependencies/integration: defines the variant metadata consumed by the core and transport shims.
- Risks/study notes: the chip info includes per-variant accel scale and temperature offset, so correct probe-time chip selection is part of the user-visible ABI.
