# Research: sources/bpf-next/drivers/acpi/acpica/psopinfo.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psopinfo.c`
- Purpose: lookup helpers over opcode metadata, plus compact opcode-to-table index maps.
- Important symbols: `acpi_ps_get_opcode_info()`, `acpi_ps_get_opcode_name()`, `acpi_ps_get_argument_count()`, `acpi_gbl_short_op_index[256]`, `acpi_gbl_long_op_index[NUM_EXTENDED_OPCODE]`, `acpi_gbl_argument_count[]`.
- Dependencies/integration: parser and interpreter hot paths use this file for constant-time opcode classification. Extended opcodes are handled by `AML_EXTENDED_OPCODE` prefix plus a second-byte index.
- Risks: invalid opcodes always map to `_UNK` metadata instead of returning null, so callers must treat “unknown” as a real class. The short/long index tables are dense, hand-maintained mappings and are easy places for specification drift bugs.
- Study notes: this file explains how ACPICA keeps parsing table-driven despite AML’s mixed 8-bit and prefixed 16-bit opcodes.
