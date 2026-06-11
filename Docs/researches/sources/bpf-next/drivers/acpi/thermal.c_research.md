# Research: sources/bpf-next/drivers/acpi/thermal.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/thermal.c`
- Purpose: ACPI thermal zone driver that reads AML trip points and temperatures, registers with the Linux thermal framework, binds ACPI cooling devices, and handles thermal notifications.
- Important symbols/configuration: `struct acpi_thermal` holds device state, trip cache, work item, and thermal zone handle; module params `act`, `crt`, `tzp`, `off`, `psv` globally override or disable trip behavior; trip discovery uses `_CRT/_HOT/_PSV/_ACx`, device lists from `_PSL/_ALx`, passive control params from `_TC1/_TC2/_TFP/_TSP`; `acpi_thermal_notify()` reacts to temperature/trip/device-change notifications.
- Dependencies/integration: depends on `thermal_lib.c` helpers, Linux thermal zone APIs, ACPI notify handler registration, workqueues, DMI quirk table, and ACPI netlink event generation.
- Risks/study notes: firmware quirks are handled aggressively, including a forced AML evaluation order workaround and Kelvin offset heuristic (`273100` vs `273200`); trip/device changes after initial registration update in-place through thermal framework trip mutation; `thermal_check_count` plus mutex suppress redundant queued updates without losing at least one pending refresh.
