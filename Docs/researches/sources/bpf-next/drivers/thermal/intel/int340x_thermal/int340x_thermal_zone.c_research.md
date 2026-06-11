# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int340x_thermal_zone.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int340x_thermal_zone.c`
- Purpose: common helper for ACPI INT340x-like thermal zones, including trip discovery, ACPI temperature reads, LPAT conversion, and trip updates.
- Key symbols: `int340x_thermal_zone_add()` builds trip arrays from `PATC`, critical/hot/passive/active ACPI methods, applies global hysteresis from `GTSH`, registers the thermal zone, and enables it; `int340x_update_one_trip()` refreshes existing trip temperatures in place.
- Dependencies/integration: ACPI thermal helper functions, optional LPAT conversion table, thermal zone registration with static `.no_hwmon = true`.
- Risks/study notes: auxiliary passive trip count from `PATC` is preallocated before standard trip probing; trip `priv` values are used to synthesize ACPI `PATx` setters and active trip indices.
