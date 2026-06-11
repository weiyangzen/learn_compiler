# Research: sources/bpf-next/drivers/acpi/utils.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/utils.c`
- Purpose: general ACPI helper library for object evaluation, package/reference extraction, handle-list utilities, hotplug method wrappers, `_DSM` support, matching/presence queries, logging helpers, and platform-table matching.
- Important symbols: `acpi_extract_package()` is a small typed package decoder driven by a format string; `acpi_evaluate_integer()`, `acpi_evaluate_reference()`, `acpi_execute_simple_method()`, `acpi_evaluate_ej0()/lck()/reg()/ost()` wrap common AML calls; `acpi_handle_list_*()` manage copied handle arrays; `acpi_dev_present()/get_first_match_dev()` walk `acpi_bus_type`; `acpi_check_dsm()` interprets function-0 support bitmaps.
- Dependencies/integration: foundational utility layer used across ACPI core and drivers; relies on ACPICA evaluation APIs, device model lookup, dynamic debug, and globals from scan/sleep code.
- Risks/study notes: several helpers return mixed kernel/ACPICA-style error conventions, so callers must inspect signatures carefully; `acpi_handle_printk()` and debug helpers may allocate and walk namespace paths, so they explicitly degrade in interrupt context; `_DSM` helper accepts arbitrary fourth-argument object types for BIOS compatibility, not just packages.
