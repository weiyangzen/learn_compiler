# Research: sources/bpf-next/drivers/acpi/acpica/dbutils.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbutils.c`
- Purpose: shared debugger utility code for command matching, output routing, external-object dumping, namestring normalization, namespace lookup, and small formatting helpers.
- Important symbols: `acpi_db_match_argument`, `acpi_db_set_output_destination`, `acpi_db_dump_external_object`, `acpi_db_prep_namestring`, `acpi_db_local_ns_lookup`, `acpi_db_uint32_to_hex_string`; obsolete helpers are gated by `ACPI_OBSOLETE_FUNCTIONS`.
- Dependencies/integration: ties debugger command parsing to ACPICA globals for console/file debug level selection, and bridges user-facing path syntax to namespace internals via `acpi_ns_internalize_name` and `acpi_ns_lookup`.
- Risks/study notes: `acpi_db_match_argument` accepts prefix matches by checking `strstr(...) == name`, so ambiguous abbreviations resolve to first match; path prep uppercases and rewrites separators in place; local namespace lookup always starts from root, not current debugger scope.
