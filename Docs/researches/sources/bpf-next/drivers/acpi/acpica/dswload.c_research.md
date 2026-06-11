# Research: sources/bpf-next/drivers/acpi/acpica/dswload.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dswload.c`
- Purpose: first namespace-load pass and callback initialization for parse/load/execute walks.
- Important symbols: `acpi_ds_init_callbacks`, `acpi_ds_load1_begin_op`, `acpi_ds_load1_end_op`.
- Configuration: pass numbers `0..3` select parse flags and callback pairs; `ACPI_PARSE_DISASSEMBLE` and `ACPI_ASL_COMPILER` add disassembler-specific behavior.
- Dependencies: namespace insertion/lookup through `acpi_ns_lookup`, parser helpers like `acpi_ps_get_next_namestring`, scope stack helpers, and object creation routines for regions/methods/fields.
- Integration role: pass 1 creates or validates namespace nodes for named AML constructs, determines scope openness, and performs early creation for some named objects so later passes can resolve references correctly.
- Risks: `Scope()` target handling is permissive for firmware compatibility, including silent type override to `ACPI_TYPE_ANY` for integer/string/buffer nodes. Method bodies skip namespace creation in load phase, deferring object creation to execution.
- Study notes: `acpi_ds_load1_begin_op` is primarily about name introduction and scope validation; `acpi_ds_load1_end_op` handles the minimal upward work needed to materialize named entities like methods and regions.
