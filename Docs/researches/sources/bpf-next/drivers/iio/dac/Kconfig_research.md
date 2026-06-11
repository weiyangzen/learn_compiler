# Research: sources/bpf-next/drivers/iio/dac/Kconfig

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/dac/Kconfig`
Purpose: Kconfig menu for IIO DAC drivers. Important configuration: entries define bus dependencies (`SPI`, `SPI_MASTER`, `I2C`, platform arches), select shared libs (`AD3552R_LIB`, `REGMAP_*`, `IIO_BUFFER`, `IIO_BACKEND`, `IIO_TRIGGERED_BUFFER`, etc.), and assign module names. Integration role: this is the build matrix tying common libs such as `AD3552R_LIB` or `STM32_DAC_CORE` to concrete drivers. Risks: some drivers have non-obvious dependency patterns, e.g. combined `(SPI_MASTER && I2C!=m) || I2C` for dual-bus drivers, or architecture-limited backend/IP-core drivers. Study notes: this file is the authoritative view of which DAC drivers are split into common/core/high-speed/helper components.
