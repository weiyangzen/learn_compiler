# Research: sources/bpf-next/drivers/iio/temperature/Kconfig

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/temperature/Kconfig`
- Purpose: Kconfig menu for temperature-related IIO drivers in this subset and beyond.
- Important symbols/config: entries in this manifest include `IQS620AT_TEMP`, `LTC2983`, `MAXIM_THERMOCOUPLE`, `HID_SENSOR_TEMP`, `MAX30208`, `MAX31856`, `MAX31865`, and `MCP9600`.
- Dependencies/integration: mixes I2C, SPI, and HID sensor-hub dependencies; some symbols select helper frameworks like `REGMAP_SPI`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`.
- Risks/study notes: module names are documented in help text; dependency/select lines are useful for tracing expected subsystem integration before reading driver code.
