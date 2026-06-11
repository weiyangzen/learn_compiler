# Research: sources/bpf-next/drivers/acpi/acpica/exresop.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exresop.c`
- Purpose: validates and converts opcode operands against runtime argument specifications from opcode metadata.
- Important symbols/config: `acpi_ex_resolve_operands` consumes `op_info->runtime_args` using `GET_CURRENT_ARG_TYPE`/`INCREMENT_ARG_LIST`; `acpi_ex_check_object_type` permits AML constants as reference-like store targets.
- Dependencies/integration: this is the executor’s type gate between parsed AML and opcode handlers, relying on `acpi_ps_get_opcode_info`, `acpi_ex_resolve_to_value`, and implicit conversion helpers for integer/buffer/string coercion.
- Risks/study notes: many AML semantics are encoded here rather than in opcode handlers, especially which operands stay as references. `ARGI_DATAREFOBJ`, target-ref variants, and `Debug` special-casing are worth tracing when store/copy behavior looks surprising.
