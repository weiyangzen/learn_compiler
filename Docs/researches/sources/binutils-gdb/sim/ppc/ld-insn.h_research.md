# Research: sources/binutils-gdb/sim/ppc/ld-insn.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/ld-insn.h`
- Purpose: data structures and APIs for parsed instructions, opcode fields, model metadata, and decode trees.
- Important symbols: `insn_field`, `insn_fields`, `opcode_field`, `insn_bits`, `insn`, `model`, `insn_table`; field-index enums for instruction/model/include/cache table rows.
- Integration role: central shared type layer between loaders (`ld-insn.c`), generators, and dump/debug tools.
- Risks/study notes: many structures are linked lists or recursive trees intended for code generation, not runtime execution; field-index enums encode the implicit column layout of `.igen` tables.
