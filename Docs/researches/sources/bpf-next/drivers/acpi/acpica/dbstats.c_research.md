# Research: sources/bpf-next/drivers/acpi/acpica/dbstats.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbstats.c`
- Purpose: debugger `STATS` subcommands for allocation, namespace object, cache/memory, mutex/misc, object-size, table, and stack statistics.
- Important symbols: `acpi_db_stat_types`, `acpi_db_display_statistics`, `acpi_db_count_namespace_objects`, `acpi_db_enumerate_object`, `acpi_db_classify_one_object`; compile-time behavior changes under `ACPI_DBG_TRACK_ALLOCATIONS`, `ACPI_USE_LOCAL_CACHE`, and `ACPI_DEBUG_OUTPUT`.
- Dependencies/integration: pulls from ACPICA global counters/lists and walks the namespace with `acpi_ns_walk_namespace`; recursive enumeration includes subobjects such as packages, device notify handlers, region handlers, and processor/thermal substructures.
- Risks/study notes: object counting is intentionally recursive and debugger-only, so double-count sensitivity and deep package recursion are accepted tradeoffs; the zeroing loop stops at `ACPI_TYPE_NS_NODE_MAX - 1`, which deserves scrutiny; `TABLES` is explicitly unimplemented.
