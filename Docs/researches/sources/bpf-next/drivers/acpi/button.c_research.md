# Research: sources/bpf-next/drivers/acpi/button.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/button.c`
- ACPI button driver for power, sleep, and lid devices; it exposes lid state via legacy procfs, reports input events through the input subsystem, and applies DMI-configured lid quirks plus a configurable initial lid-state policy.
- Important symbols are `struct acpi_button`, `acpi_lid_evaluate_state()`, `acpi_lid_notify_state()`, `lid_init_state`, `lid_report_interval`, and the probe path that selects behavior from ACPI HIDs and installs either fixed-event or notify handlers.
- Integration/risk notes: lid handling explicitly compensates for firmware that misses or misreports open/close transitions, but the code assumes a single interesting lid device, uses global procfs state, and there is a visible install/remove asymmetry for non-fixed notify handlers (`ACPI_ALL_NOTIFY` vs `ACPI_DEVICE_NOTIFY`) worth checking during study.
