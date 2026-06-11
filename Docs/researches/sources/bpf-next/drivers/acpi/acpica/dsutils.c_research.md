# Research: sources/bpf-next/drivers/acpi/acpica/dsutils.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsutils.c`
- Purpose: general dispatcher helpers for implicit returns, result liveness, operand creation/resolution, and namepath evaluation during AML execution.
- Important symbols: `acpi_ds_clear_implicit_return`, `acpi_ds_do_implicit_return`, `acpi_ds_is_result_used`, `acpi_ds_delete_result_if_not_used`, `acpi_ds_create_operand(s)`, `acpi_ds_resolve_operands`, `acpi_ds_evaluate_name_path`.
- Configuration/behavior flags: implicit return support is gated by `acpi_gbl_enable_interpreter_slack`; parse flags like `ACPI_PARSEOP_IN_STACK` and `ACPI_PARSEOP_TARGET` alter whether values come from the result stack, become targets, or are looked up in the namespace.
- Dependencies: heavy coupling to parser metadata (`acpi_ps_get_opcode_info`, AML opcode classes), namespace lookup (`acpi_ns_lookup`), interpreter conversion/resolution (`acpi_ex_resolve_to_value`, `acpi_ds_init_object_from_op`), and the walk-state operand/result stacks.
- Integration role: this file is the glue that turns parse-tree arguments into interpreter operands and decides whether intermediate results survive upward in the tree or are dropped.
- Risks: many paths rely on exact operand-stack bookkeeping; cleanup in `acpi_ds_create_operands` is intentionally manual. `AML_CONDITIONAL_REF_OF_OP` and null namepaths are special-cased, so behavior differs from ordinary lookup failures. Integer namepath results are copied to preserve value semantics after resolution.
- Study notes: `acpi_ds_is_result_used` is central to ACPICA’s “implicit return” compatibility behavior and to avoiding orphaned temporary objects.
