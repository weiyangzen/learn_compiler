# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3406_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3406_thermal.c`
- Purpose: exposes an ACPI display participant as a cooling device that throttles backlight brightness.
- Key symbols: `int3406_thermal_get_limit()` reads ACPI `DDDL`/`DDPC` bounds; `int3406_thermal_set_cur_state()` maps thermal state to ACPI brightness levels then to raw backlight values; `int3406_notify()` refreshes bounds on firmware notification.
- Dependencies/integration: ACPI video brightness tables, raw backlight device, thermal cooling device registration.
- Risks/study notes: assumes ACPI brightness percentages correspond to visible brightness, not power; mapping from raw brightness back to ACPI levels is approximate and searches for the nearest higher firmware level.
