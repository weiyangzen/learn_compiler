# Research: sources/bpf-next/drivers/acpi/acpica/nsload.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsload.c`
- Purpose: loads ACPI tables into the namespace and initializes resulting objects.
- Important symbols: `acpi_ns_load_table`; obsolete and future unload helpers are behind feature macros.
- Dependencies: table bookkeeping `acpi_tb_*`, parser entry `acpi_ns_parse_table`, namespace-by-owner cleanup, interpreter-wrapped `acpi_ds_initialize_objects`.
- Integration role: top-level table-load transaction: assign owner ID, parse/load namespace, roll back on failure, then initialize objects/methods.
- Risks: table-load failures trigger owner-based namespace deletion; `AE_ALREADY_EXISTS` and missing `Scope` targets are explicitly called out as bad load cases.
- Study notes: current parse path is single-pass execution-oriented via `acpi_ns_parse_table`; table loaded flag is only set after successful namespace parse.
