# Research: sources/binutils-gdb/include/opcode/pyr.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/pyr.h`
- Early Pyramid opcode-table header with an embedded opcode array and a bitmask model for legal operand-mode combinations.
- Important symbols: `struct pyr_datum`, `pyr_insn_format`, operand-mode mask comments, convenience masks (`GEN_TO_REG`, `ANY`, `CONVERT`, etc.), `struct pyr_opcode`, `pyr_opcodes[]`.
- Integration role: each opcode entry defines mnemonic, operand count, operand-format string, legal mode bitmask, and compact opcode byte; the comments imply the assembler/disassembler interprets operands via mode masks rather than a richer per-operand schema.
- Dependencies: none explicit.
- Risks: many entries still use `UNKNOWN` masks, so validation is incomplete by design; `pyr_opcodes[]` is a non-`static` header definition; comments openly describe the file as an initial attempt, and the trailing disabled block shows large gaps in operand understanding.
- Study notes: this file is historically informative as much as technically useful. The mode-mask comment is the real key; the opcode table itself is sparse and partially provisional.
