# Research: sources/bpf-next/drivers/iio/humidity/Kconfig

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/Kconfig`
Purpose: Kconfig menu for IIO humidity sensor drivers. Important configuration: per-driver `tristate` options, bus dependencies (`I2C`, `SPI`, `GPIOLIB`, `HID_SENSOR_HUB`), and selected helper subsystems such as `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `CRC7`, `CRC8`, `REGMAP_I2C`, and `REGMAP_SPI`. Integration role: this is the build-time contract determining which humidity drivers and helper transport modules are compiled. Risks/study notes: several drivers select buffering helpers automatically, so enabling them pulls in extra IIO infrastructure; `HTS221` splits transport/core options and relies on hidden `HTS221_I2C` / `HTS221_SPI`.
