# Research: sources/bpf-next/drivers/acpi/acpi_apd.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_apd.c`
- Purpose: ACPI scan handler that turns certain firmware-described devices into platform devices, optionally attaching fixed clocks and built-in properties.
- Important symbols: `struct apd_device_desc`, `struct apd_private_data`, `acpi_apd_setup()`, architecture/vendor-specific descriptor tables, `fch_misc_setup()`, `acpi_apd_create_device()`, and `acpi_apd_init()`.
- Dependencies/integration: uses `acpi_create_platform_device()` from the ACPI core, fixed-clock registration, and `acpi_scan_add_handler()`. IDs map ACPI HIDs to descriptor payloads stored in `driver_data`.
- Risks/study notes: it is mostly glue, but error-path hygiene matters. `fch_misc_setup()` has visible cleanup asymmetry around resource-list handling on early returns. Device descriptors are a compact lookup table worth scanning before looking at specific platform-device consumers.
