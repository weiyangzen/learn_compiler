# Research: sources/bpf-next/drivers/iio/imu/smi330/Kconfig

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/smi330/Kconfig`
Purpose: build-time entry points for the Bosch SMI330 family. `CONFIG_SMI330` is a shared hidden core selected by `SMI330_I2C` and `SMI330_SPI`, and it pulls in `IIO_BUFFER` plus `IIO_TRIGGERED_BUFFER`; bus drivers additionally select the appropriate regmap backend. Integration role is to split transport modules from the reusable core. Risk/study note: no direct user prompt for the core symbol, so enablement is transport-driven.
