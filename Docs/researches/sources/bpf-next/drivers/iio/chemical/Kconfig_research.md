# Research: sources/bpf-next/drivers/iio/chemical/Kconfig

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/Kconfig`
Large Kconfig menu for chemical/environmental sensors across I2C, SPI, and serdev. It defines standalone drivers plus shared core/transport splits like `BME680` + `BME680_I2C/SPI`, `ENS160` + `ENS160_I2C/SPI`, and `SCD30_CORE` + transport frontends, with many drivers selecting `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`. Integration role is dependency and feature selection; study note is that buffer support is explicitly opt-in at Kconfig level for buffered drivers.
