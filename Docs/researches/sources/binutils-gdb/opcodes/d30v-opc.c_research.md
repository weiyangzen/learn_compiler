# Research: sources/binutils-gdb/opcodes/d30v-opc.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/d30v-opc.c`
- Purpose: Static ISA description for D30V: register aliases, opcode table, operand descriptors, format descriptors, and condition/ECC name tables.
- Important symbols: `pre_defined_registers[]`, `reg_name_cnt()`, `d30v_opcode_table[]`, `d30v_operand_table[]`, `d30v_format_table[]`, `d30v_ecc_names[]`, `d30v_cc_names[]`.
- Dependencies: Uses `opcode/d30v.h` for type definitions and constants. Consumed by `d30v-dis.c` and likely assembler logic elsewhere.
- Integration role: This is the authoritative mapping from instruction encoding to names, operands, and execution-unit/flag metadata. `lookup_opcode` in the disassembler traverses `d30v_opcode_table` and then `d30v_format_table`.
- Risks: Correct decoding depends on sorted/grouped opcode entries and on format-table modifier discrimination. The `Fake` operand exists purely to carry encoded selector bits for `mvfsys/mvtsys`; generic consumers must not print it.
- Study notes: Operand descriptors separate bit size from bit position and flags like `OPERAND_PCREL`, `OPERAND_SHIFT`, `OPERAND_CONTROL`, which makes the disassembler largely table-driven. Multiple format variants reuse the same opcode mnemonic with different operand layouts.
