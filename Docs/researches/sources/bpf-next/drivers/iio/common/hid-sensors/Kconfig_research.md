# Research: sources/bpf-next/drivers/iio/common/hid-sensors/Kconfig

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/hid-sensors/Kconfig`
Kconfig for HID sensor common code and trigger support. `HID_SENSOR_IIO_COMMON` depends on `HID_SENSOR_HUB`, while `HID_SENSOR_IIO_TRIGGER` additionally depends on `IIO_BUFFER` and selects trigger infrastructure. Integration role is splitting shared attribute parsing from buffering/trigger runtime. Study note: trigger support is optional even when common attribute code is present.
