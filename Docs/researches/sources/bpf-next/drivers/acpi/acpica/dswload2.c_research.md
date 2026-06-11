# Research: sources/bpf-next/drivers/acpi/acpica/dswload2.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dswload2.c`
- Purpose: second namespace-load pass; resolves named references, creates deferred field/name/method objects, and finalizes scope behavior before execution.
- Important symbols: `acpi_ds_load2_begin_op`, `acpi_ds_load2_end_op`.
- Dependencies: namespace lookups in execute/load-pass2 modes, scope stack management, field/region/method creation helpers, region initialization via `acpi_ev_initialize_region`, and optional `ACPI_EXEC_APP` init-file hooks.
- Integration role: load pass 2 bridges parse-time names to concrete namespace objects and attached runtime objects. It also resolves method-call targets and handles deferred opcodes such as fields and regions.
- Risks: mode-sensitive flags (`ACPI_NS_TEMPORARY`, `ACPI_NS_PREFIX_MUST_EXIST`, `ACPI_PARSE_MODULE_LEVEL`) change lookup semantics substantially. Scope target type override rules mirror pass 1 and preserve questionable firmware behavior. Temporary nodes are created during execution-mode namespace mutations.
- Study notes: compare the `AML_INT_NAMEPATH_OP`, `AML_SCOPE_OP`, and default named-op paths in `acpi_ds_load2_begin_op`; they each use distinct lookup semantics and are key to understanding ACPICA’s multi-pass loader.
