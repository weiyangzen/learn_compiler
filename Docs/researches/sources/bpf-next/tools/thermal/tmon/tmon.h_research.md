# Research: sources/bpf-next/tools/thermal/tmon/tmon.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/thermal/tmon/tmon.h`
- Purpose: shared ABI for TMON data structures, globals, limits, and cross-file function prototypes.
- Important symbols/config: fixed maxima like `MAX_NR_TZONE`, `MAX_NR_CDEV`, `MAX_NR_TRIP`; sysfs/log constants `THERMAL_SYSFS`, `TMON_LOG_FILE`; controller structs `pid_params`, `thermal_data_record`, `tz_info`, `cdev_info`, `tmon_platform_data`.
- Dependencies/integration: ties `tmon.c`, `tui.c`, controller code, and sysfs probing together via extern globals (`ptdata`, `trec`, `p_param`, `tmon_log`, `input_lock`, etc.).
- Risks/study notes: many fixed-size arrays and bitmaps imply hard caps and possible truncation; several globals make lifecycle/concurrency tightly coupled across translation units.
