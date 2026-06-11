# Research: sources/bpf-next/tools/thermal/tmon/sysfs.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/tmon/sysfs.c`
- Purpose: sysfs discovery and polling layer for `tmon`, covering thermal zones, trip points, cooling-device bindings, temperature history, and control-device writes.
- Important symbols: global `ptdata`, `trip_type_name[]`, `trec[]`, `cur_thermal_record`; helpers `sysfs_set_ulong()`, `sysfs_get_ulong()`, `sysfs_get_string()`, `probe_cdev()`, `get_trip_point_data()`, `find_tzone_tp()`, `find_tzone_cdev()`, `scan_tzones()`, `scan_cdevs()`, `probe_thermal_sysfs()`, `update_thermal_data()`, `set_ctrl_state()`, `get_ctrl_state()`.
- Dependencies: sysfs thermal ABI, many globals/types/macros from `tmon.h`, libc directory scanning, syslog.
- Integration role: hardware/topology model and runtime sensor/control I/O backend for `tmon`.
- Risks: string parsing is brittle (`strtok()` mutates input, `get_instance_id()` assumes token structure); many helpers ignore return values from sysfs reads/writes. `sysfs_set_ulong()` and `sysfs_get_ulong()` compute `ret` but always return `0` on success paths regardless of actual conversion count.
- Study notes: `probe_thermal_sysfs()` first counts max instances to size arrays, then rescans to populate zone/cdev metadata. `update_thermal_data()` also logs samples and cooling-device state, making it the main periodic data collection path.
