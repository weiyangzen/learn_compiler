# Research: sources/bpf-next/drivers/acpi/acpica/psopcode.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psopcode.c`
- Purpose: static master AML opcode metadata table.
- Important symbols: `acpi_gbl_aml_op_info[AML_NUM_OPCODES]`, populated via `ACPI_OP(...)`. Each entry carries parser args, interpreter args, object type, class, execution type, and flags such as `AML_HAS_ARGS`, `AML_NAMED`, `AML_DEFER`, `AML_NSOBJECT`, `AML_CREATE`.
- Dependencies/integration: consumed by parser and interpreter dispatch code to decide allocation shape, parse strategy, namespace behavior, and operand semantics.
- Risks: this table is a schema-like single source of truth; any mismatch between opcode metadata and actual parser/interpreter expectations will cascade widely. Internal pseudo-opcodes (`AML_INT_*`) share the same table, so parser-only semantics live beside real AML opcodes.
- Study notes: the large comment block is valuable because it summarizes which opcodes create namespace nodes, open scopes, or defer executable bodies.
