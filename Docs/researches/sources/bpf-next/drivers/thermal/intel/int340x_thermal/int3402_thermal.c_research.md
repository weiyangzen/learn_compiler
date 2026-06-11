# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3402_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3402_thermal.c`
- Purpose: ACPI memory-temperature participant driver wrapping the common INT340x thermal zone helper.
- Key symbols: `int3402_notify()` only reacts meaningfully to `INT3402_THERMAL_EVENT`; probe requires ACPI `_TMP` to exist and uses `int340x_thermal_zone_add()`.
- Dependencies/integration: ACPI notify handler + common zone helper.
- Risks/study notes: performance-changed event is recognized but ignored; no device-specific sysfs or control path beyond the common zone.
