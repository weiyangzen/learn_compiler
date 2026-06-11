# Research: sources/binutils-gdb/include/opcode/score-inst.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/score-inst.h`
- Purpose: shared SCORE instruction encoding constants and operand taxonomy for assembler/linker code. It mixes opcode fragments, operand-shift metadata, instruction classes, and immediate-type enums.
- Important symbols: load/store opcode masks and subopcode constants; `score_insn_type` and `score_data_type` enums describing operand layouts and immediate ranges; operand-shift tags like `OP_SH_REGD`, `OP16_SH_I45`; `insn_class`; external globals `score3` and `score7`.
- Dependencies/integration/risks: comments explicitly say the globals are shared by `tc-score.c` and `elf32-score.c`, so this header is part of a cross-module contract. Risks include the very dense enum namespace, magic numeric encodings, and typographical inconsistencies in comments/names that make manual auditing of encoding rules error-prone.
