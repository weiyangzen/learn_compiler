# Research: sources/bpf-next/drivers/iio/common/ssp_sensors/Makefile

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/ssp_sensors/Makefile`
Build rules for Samsung SSP pieces. `sensorhub.o` is a multi-object module from `ssp_dev.o` and `ssp_spi.o`, and `ssp_iio.o` provides the common IIO layer. Integration is conventional Kbuild aggregation. No behavioral logic is present here.
