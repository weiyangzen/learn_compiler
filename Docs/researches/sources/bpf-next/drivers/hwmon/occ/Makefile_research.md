# Research: sources/bpf-next/drivers/hwmon/occ/Makefile

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/Makefile`
- Purpose: build wiring for OCC common code and transport drivers.
- Important symbols/configuration: `occ-hwmon-common-objs := common.o sysfs.o`; transport objects are `p8_i2c.o` and `p9_sbe.o`; `obj-*` lines tie them to `CONFIG_SENSORS_OCC*`.
- Integration role: common parser/sysfs code is always linked when hidden `CONFIG_SENSORS_OCC` is selected by either transport option.
- Risks/study notes: layout makes the common code a separate object library rather than duplicated into each frontend.
