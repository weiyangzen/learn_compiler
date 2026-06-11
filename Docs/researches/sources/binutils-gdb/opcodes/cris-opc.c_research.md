# Research: sources/binutils-gdb/opcodes/cris-opc.c

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cris-opc.c`
- Purpose: Handwritten CRIS opcode/spec-register database and condition-name tables used by the non-CGEN CRIS assembler/disassembler path.
- Important symbols: `cris_spec_regs[]` captures special-register numbers, sizes, applicable ISA versions, and ambiguity warnings; `cris_support_regs[]` names support registers; `cris_opcodes[]` is the main opcode table; `cris_cc_strings[]` and `cris_cond15s[]` provide condition-code spellings.
- Dependencies: `opcode/cris.h` for constants, operand handler ids, version tags, and opcode bit definitions.
- Integration role: `cris-dis.c` walks `cris_opcodes[]` for matching and rendering, while assembler-side code can use the same table plus the inline operand-language documentation to parse and encode instructions. This file is the hand-authored counterpart to the generated CGEN description.
- Risks: table order is explicitly significant. Same-mnemonic entries must stay contiguous for the assembler, and earlier entries can intentionally win ties in disassembly. Version overlaps and ambiguous register names are resolved by ordering plus applicability/warning metadata, so “cleanup” refactors can change behavior.
- Study notes: the long comment documenting the `args` mini-language is essential. Much of CRIS decoding is driven by those single-character operand descriptors (`s`, `S`, `N`, `p`, `B`, `m`, `z`, etc.), not by separate parser code.
