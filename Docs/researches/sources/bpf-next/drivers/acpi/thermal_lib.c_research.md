# Research: sources/bpf-next/drivers/acpi/thermal_lib.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/thermal_lib.c`
- Purpose: shared helper library for reading ACPI thermal trip temperatures and converting them into kernel thermal units.
- Important symbols: `acpi_trip_temp()` evaluates a named object and range-checks against hard-coded deci-Kelvin bounds `2180..4480`; low-level exports `acpi_active_trip_temp()`, `acpi_passive_trip_temp()`, `acpi_hot_trip_temp()`, `acpi_critical_trip_temp()` preserve deci-Kelvin/invalid semantics; `thermal_acpi_*` wrappers convert to millicelsius.
- Dependencies/integration: consumed by `thermal.c` and potentially other thermal users; exports both namespace-qualified and plain GPL symbols.
- Risks/study notes: out-of-range firmware values are normalized to `THERMAL_TEMP_INVALID` rather than failing the method call, so callers must distinguish “AML ran but data was bogus” from transport failure.
