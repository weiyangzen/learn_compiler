# Research: sources/bpf-next/drivers/acpi/acpica/psutils.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psutils.c`
- Purpose: parser-local utility routines for parse-op allocation, initialization, freeing, and a few low-level character/name helpers.
- Important symbols: `acpi_ps_create_scope_op()`, `acpi_ps_init_op()`, `acpi_ps_alloc_op()`, `acpi_ps_free_op()`, `acpi_ps_is_leading_char()`, `acpi_ps_get_name()`, `acpi_ps_set_name()`.
- Dependencies/integration: allocation shape is driven by opcode flags from `acpi_ps_get_opcode_info()`, selecting generic vs extended parse-object caches (`acpi_gbl_ps_node_cache`, `acpi_gbl_ps_node_ext_cache`). Scope creation seeds the root parse op with `ACPI_ROOT_NAME`.
- Risks: parse-object layout depends on `common.flags` such as `ACPI_PARSEOP_GENERIC`; name accessors silently no-op for generic ops. Cache misuse would corrupt parser state broadly because these objects are reused heavily.
- Study notes: this file shows the parser’s memory-optimization strategy: generic parse ops are the fast path, while named/deferred/bytelist ops use larger cached objects.
