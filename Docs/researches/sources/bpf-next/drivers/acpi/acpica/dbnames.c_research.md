# Research: sources/bpf-next/drivers/acpi/acpica/dbnames.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbnames.c`
- Purpose: namespace-oriented debugger commands: scope changes, namespace dumps, wildcard name search, predefined-name validation, object listings/counts, field reads, integrity checks, reference scans, and `_PRT`-based bus inspection.
- Important symbols: `acpi_db_object_types` maps CLI object keywords to ACPI types; `acpi_db_set_scope`, `acpi_db_dump_namespace*`, `acpi_db_find_name_in_namespace`, `acpi_db_display_objects`, `acpi_db_display_fields`, `acpi_db_check_integrity`, `acpi_db_get_bus_info`.
- Dependencies/integration: mostly built around `acpi_walk_namespace`, pathname helpers, `acpi_get_object_info`, object dumping helpers, and predefined-name metadata/compliance checks. It is a read-heavy debugger surface over ACPICA namespace state.
- Risks/study notes: scope handling mutates global debugger scope buffers and accepts relative paths; wildcard matching is fixed to 4-char namesegs with `?`; field display assumes region-field attachment layout is valid; `display_count_arg` is unused in `acpi_db_display_objects`, suggesting a stale interface.
