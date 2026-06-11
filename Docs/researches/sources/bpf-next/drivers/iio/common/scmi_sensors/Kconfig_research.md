# Research: sources/bpf-next/drivers/iio/common/scmi_sensors/Kconfig

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/scmi_sensors/Kconfig`
Menu entry for the SCMI-backed IIO driver. `IIO_SCMI` depends on `ARM_SCMI_PROTOCOL` and selects IIO buffer/kfifo support. Integration role is enabling a generic accelerometer/gyroscope bridge over the SCMI sensor protocol. Study note: indentation appears inconsistent on `depends on`/`select` lines, but semantics are clear.
