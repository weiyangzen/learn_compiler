# Research: sources/bpf-next/drivers/hwmon/adcxx.c

Source group: `group-001878-ed3e7d1a74c8`
Grouped report: `Docs/researches/groups/group-001878-ed3e7d1a74c8_research.md`

## `sources/bpf-next/drivers/hwmon/adcxx.c`
- Purpose: generic SPI hwmon driver for National Semiconductor ADCxx1/2/4/8S converters, exposing channel voltages and a user-adjustable reference voltage.
- Important symbols/config: `struct adcxx` stores channel count and `reference` in mV; SPI ID table encodes number of channels; sysfs attributes are manually created from a static `ad_input[]` table.
- Core logic: `adcxx_show` performs either plain `spi_read` for single-channel parts or `spi_write_then_read` with channel-select bits for multichannel parts, then scales 12-bit raw data by the current reference; `in_max` acts as the reference-voltage knob rather than a hardware limit.
- Dependencies/integration: SPI subsystem, manual `device_create_file` / `hwmon_device_register`, mutex for serialized transfers.
- Risks/study notes: no devm-managed hwmon/sysfs setup, so cleanup is manual; all device variants are treated as 12-bit with lower-resolution parts relying on zeroed low bits; exported `in_max` is semantic overload for reference voltage, not a sensor threshold.
