# Research: sources/bpf-next/drivers/acpi/acpica/nsdump.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsdump.c`
- Purpose: debug-only namespace dumping utilities for summaries, raw object state, and full paths.
- Important symbols: `acpi_ns_print_pathname`, `acpi_ns_dump_one_object`, `acpi_ns_dump_objects`, `acpi_ns_dump_object_paths`, `acpi_ns_dump_entry`; extra obsolete/ASL-only helpers behind feature macros.
- Important configuration: compiled only with `ACPI_DEBUG_OUTPUT` or `ACPI_DEBUGGER`; some functions further gated by `ACPI_OBSOLETE_FUNCTIONS` or `ACPI_ASL_COMPILER`.
- Dependencies: namespace walk APIs, debug globals `acpi_dbg_level`, path builders, object accessors, dump macros.
- Integration role: developer diagnostics for inspecting namespace topology, ownership, attached objects, and pathnames.
- Risks: mostly observational, but it deliberately locks the namespace for full dumps; raw object dumping follows internal pointers and assumes descriptor integrity.
- Study notes: summary mode prints type-specific fields like method AML pointers, region address/length, field offsets; path-dump mode first computes max depth to align output.
