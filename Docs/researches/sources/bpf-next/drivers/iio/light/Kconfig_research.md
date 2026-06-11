# Research: sources/bpf-next/drivers/iio/light/Kconfig

Source group: `group-001952-38da0ee56b81`
Grouped report: `Docs/researches/groups/group-001952-38da0ee56b81_research.md`

## `sources/bpf-next/drivers/iio/light/Kconfig`
- Purpose: build-time menu for IIO light/proximity/color/UV sensor drivers; entries are explicitly kept in alphabetical order.
- Important configuration: each `config` gates one driver/module name and encodes bus/subsystem dependencies (`I2C`, `ACPI`, `HID_SENSOR_HUB`, `MFD_*`, `(I2C || SPI)`), plus helper selections such as `REGMAP_I2C`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `IIO_GTS_HELPER`, and split transport symbols like `ST_UVIS25_{I2C,SPI}`.
- Integration/study notes: this file is the top-level feature matrix for the light-sensor subtree and explains why some drivers expose buffered/event features while others are direct-mode only. Good places to study capability differences are the `select` lines and the few compound drivers (`APDS9960`, `AS73211`, `ST_UVIS25`, ChromeOS EC, HID).
