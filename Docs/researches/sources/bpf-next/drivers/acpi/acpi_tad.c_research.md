# Research: sources/bpf-next/drivers/acpi/acpi_tad.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_tad.c`
- Purpose: ACPI Time and Alarm Device driver exposing wake timers, status, capabilities, optional real-time control, and optional RTC-class integration.
- Important symbols: capability bits `ACPI_TAD_*`, packed `struct acpi_tad_rt`, `_GCP/_GRT/_SRT/_STV/_TIV/_STP/_TIP/_CWS/_GWS` method wrappers, sysfs attrs for AC/DC alarms and policies, capability-driven visibility logic, and RTC ops.
- Dependencies/integration: matches `ACPI000E`, relies on runtime PM and the ACPI PM domain, can register an RTC device, and exposes most functionality through sysfs on the platform device.
- Risks/study notes: the probe path is capability-sensitive and firmware-facing. One visible bug-risk is `if (ACPI_TAD_AC_WAKE)` in `acpi_tad_probe()`, which tests a constant bit value rather than `caps`. The real-time sysfs input format is rigid colon-separated fields, and AML method return-value conventions are used heavily.
