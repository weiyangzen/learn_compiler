# Research: sources/bpf-next/drivers/acpi/acpica/dbcmds.c

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbcmds.c`
- Purpose: implements miscellaneous AML debugger commands for namespace lookup, sleep simulation, table display/unload, notifications, OSI interface inspection, resource dumping, GED/GPE/SCI simulation, and method tracing.
- Important symbols: `acpi_db_convert_to_node`, `acpi_db_sleep`, `acpi_db_display_table_info`, `acpi_db_send_notify`, `acpi_db_display_template`, `acpi_db_display_resources`, `acpi_db_generate_interrupt`, `acpi_db_generate_gpe`, `acpi_db_trace`.
- Dependencies/integration: pulls in common ACPICA core, events, debugger, namespace, resource, and table APIs. Resource-oriented paths exercise both evaluation and round-trip conversion (`acpi_dm_test_resource_conversion` compares original AML against reconstructed AML).
- Risks: `acpi_db_convert_to_node` accepts raw hexadecimal addresses and only does readability/descriptor-type checks, so debugger misuse can still wander into bad objects. Many paths reuse global debugger buffers and redirect debug output state globally.
- Study notes: the resource comparison helper is a good entry point for understanding ACPICA’s AML-resource round-trip expectations, especially descriptor-by-descriptor length/data comparisons and handling of `_CRS`, `_PRS`, `_PRT`, `_AEI`.
