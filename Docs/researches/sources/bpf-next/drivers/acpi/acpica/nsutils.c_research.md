# Research: sources/bpf-next/drivers/acpi/acpica/nsutils.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsutils.c`
- Purpose: namespace utility layer for pathname handling, node validation, namespace teardown, and locked/unlocked path lookup.
- Important symbols: name conversion pipeline `acpi_ns_get_internal_name_length()`, `acpi_ns_build_internal_name()`, `acpi_ns_internalize_name()`, `acpi_ns_externalize_name()`. Also `acpi_ns_validate_handle()`, `acpi_ns_get_node_unlocked()`, `acpi_ns_get_node()`, `acpi_ns_opens_scope()`, `acpi_ns_local()`.
- Dependencies/integration: depends on AML encoding constants (`AML_ROOT_PREFIX`, `AML_DUAL_NAME_PREFIX`, `AML_MULTI_NAME_PREFIX`) and global namespace metadata (`acpi_gbl_ns_properties`, `acpi_gbl_root_node`). Lookup bridges external ASL-style names into `acpi_ns_lookup()`.
- Risks: pathname conversion is strict about internal/external format consistency and returns `AE_BAD_PATHNAME` on malformed streams. Handle validation is pointer-type based, not opaque-ID based, so safety relies on descriptor tagging and unload discipline.
- Study notes: this file is the boundary between printable namespace paths and internal AML namestrings. `acpi_ns_get_node_unlocked()` shows the standard lookup path: external string -> internal name -> `acpi_ns_lookup()`.
