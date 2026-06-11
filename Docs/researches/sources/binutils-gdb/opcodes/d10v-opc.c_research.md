# Research: sources/binutils-gdb/opcodes/d10v-opc.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/d10v-opc.c`
- Purpose: Defines D10V register aliases, operand encodings, and the full opcode table used by assembler/disassembler code.
- Important symbols: `d10v_predefined_registers[]` maps canonical and preferred names (`sp`, `link`, control-register aliases); `d10v_reg_name_cnt()` exposes table length; `d10v_operands[]` defines bit width, shift, and flags for operand kinds; `d10v_opcodes[]` is the instruction database.
- Dependencies: Uses `opcode/d10v.h` structure/flag definitions. Consumed directly by `d10v-dis.c` and likely by the assembler side in other files not shown.
- Integration role: Central declarative ISA description for D10V. The disassembler searches this table by `(mask & insn) == opcode` and then uses operand indices to format fields.
- Risks: Matching depends on table order for overlapping masks; the file explicitly documents one such dependency (`sac/sachi` before `rac/rachi`). Duplicate alias entries and fake opcodes (`OPCODE_FAKE`) are intentional but easy to mishandle in tooling.
- Study notes: Operand-table macros (`RSRC`, `RDST`, etc.) are local symbolic indices only for table construction. Fake opcodes encode family/group metadata rather than directly decodable instructions.
