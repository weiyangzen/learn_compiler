# Research: sources/bpf-next/drivers/iio/common/hid-sensors/Makefile

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/hid-sensors/Makefile`
Build file for HID sensor common modules. It creates `hid-sensor-iio-common.o` from `hid-sensor-attributes.o` and separately builds `hid-sensor-trigger.o` behind its config. Integration is standard Kbuild composition. No runtime logic here.
