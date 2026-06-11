# Research: sources/bpf-next/drivers/iio/common/ssp_sensors/Kconfig

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/ssp_sensors/Kconfig`
Kconfig for Samsung SSP sensorhub support and its shared IIO commons. `IIO_SSP_SENSORHUB` depends on SPI and selects `MFD_CORE`; `IIO_SSP_SENSORS_COMMONS` depends on the sensorhub config and selects buffer/kfifo support. Integration role is separating the transport hub from IIO helper code. Study note: this subset only includes the header/Makefile side, not the corresponding `.c` implementations.
