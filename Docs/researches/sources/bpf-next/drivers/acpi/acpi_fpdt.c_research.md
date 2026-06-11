# Research: sources/bpf-next/drivers/acpi/acpi_fpdt.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_fpdt.c`
- Purpose: parses the Firmware Performance Data Table and exposes boot/suspend/resume timing records in sysfs, plus raw subtable binaries.
- Important symbols: local FPDT/FBPT/S3PT record structs, `FPDT_ATTR` macro-generated attributes, `fpdt_process_subtable()`, `record_resume/record_suspend/record_boot`, and `fs_initcall(acpi_init_fpdt)`.
- Dependencies/integration: reads the ACPI `FPDT` table, maps physical subtables, creates sysfs groups under `acpi_kobj`, and publishes raw subtable contents via bin attributes.
- Risks/study notes: record pointers are kept into permanently mapped subtable memory. Cleanup on intermediate errors is partial, and the first header mapping path has a visible unmap gap on signature mismatch. Good study target if raw-table-to-sysfs exposure behavior matters.
