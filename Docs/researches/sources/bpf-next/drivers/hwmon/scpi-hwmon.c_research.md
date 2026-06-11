# Research: sources/bpf-next/drivers/hwmon/scpi-hwmon.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/scpi-hwmon.c`
- Purpose: hwmon/thermal bridge for legacy SCPI sensor firmware.
- Important symbols: per-platform scale tables (`scpi_scale`, `gxbb_scpi_scale`); `struct sensor_data` carries SCPI metadata plus dynamically named sysfs attributes; `scpi_scale_reading()` converts firmware units into standard hwmon units.
- Dependencies/config: SCPI ops, platform OF match data, hwmon with manually assembled attribute groups, thermal framework.
- Integration role: probe enumerates SCPI sensors, builds `*_input` and `*_label` sysfs files for supported classes, registers a hwmon device with groups, and registers temperature sensors with DT thermal zones where applicable.
- Risks/study notes: attribute creation is fully dynamic and index naming differs by class (`in0`, `temp1`, etc.); unsupported classes are silently skipped; temperature values are treated as signed by convention, not by explicit protocol typing.
