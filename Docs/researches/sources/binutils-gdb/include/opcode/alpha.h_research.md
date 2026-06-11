# Research: sources/binutils-gdb/include/opcode/alpha.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/opcode/alpha.h`
- Purpose: shared metadata schema for Alpha opcode and operand tables used by assembler/disassembler components.
- Important symbols/config: `struct alpha_opcode`, `alpha_opcodes[]`, CPU availability flags `AXP_OPCODE_*`, `AXP_OP` opcode extractor; `struct alpha_operand`, `alpha_operands[]`, operand syntax/type flags like `AXP_OPERAND_IR`, `RELATIVE`, `SIGNED`, optional-default flags; register number constants.
- Dependencies/integration: consumers use the tables plus optional insert/extract callbacks to encode/decode instruction operands and print syntax.
- Risks: table-driven decoding assumes stable operand indices and flag meanings; callback-based insertion/extraction means correctness is split between data tables and custom code.
- Study notes: this is a classic libopcodes design: a compact opcode table plus a reusable operand-description table.
