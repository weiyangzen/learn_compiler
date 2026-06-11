# Research: sources/binutils-gdb/opcodes/pdp11-opc.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/pdp11-opc.c`
Purpose: static PDP-11 opcode and alias tables used by the assembler/disassembler.

Important symbols/configuration: `pdp11_opcodes[]` stores mnemonic, opcode pattern, mask, operand-shape type, ISA subset tag, and a catch-all illegal entry at the end. `pdp11_aliases[]` defines alternate spellings such as `bhis`/`blo` and floating `xxxd` names. `pdp11_num_opcodes` and `pdp11_num_aliases` are exported counts.

Dependencies: `opcode/pdp11.h` defines `struct pdp11_opcode`, `PDP11_OPCODE_*`, and ISA subset constants like `PDP11_BASIC`, `PDP11_FPP`, `PDP11_CIS`.

Integration role: `pdp11-dis.c` relies on this table order for first-match decode. The alias table is likely used by assembler-side consumers, but only its definition is visible here.

Risks: table ordering is semantic because decode is first-match; commented-out illegal ranges show some gaps are intentionally left implicit. The disassembler’s illegal fallback also depends on the final zero-mask entry remaining last.

Study notes: instruction-family coverage spans base PDP-11, EIS/FIS/FPP/CIS, microcode-specific opcodes, and synonym mnemonics; operand shape classification is compact and drives nearly all disassembly behavior.
