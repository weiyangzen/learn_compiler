# Research: sources/binutils-gdb/include/opcode/tic4x.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/tic4x.h`
- Purpose: full opcode system for TMS320C3x/C4x, including register/condition/indirect tables, operand grammar, class-expansion macros, and the final `tic4x_insts[]` table.
- Important symbols: CPU-detection macros, bitfield extract/insert helpers, register enums/tables, condition and indirect-mode tables, `tic4x_inst` schema, opcode-level flags (`OP_C3X`, `OP_C4X`, `OP_ENH`, etc.), and many class macros (`A_CLASS_INSN`, `M_CLASS_INSN`, `QC_CLASS_INSN`, ... ) that generate repetitive instruction variants.
- Dependencies/integration/risks: the instruction table is macro-generated from a compact operand-language described in the long comment, so parser/disassembler code must interpret the `args` string exactly. Main risks are table complexity, synonym ordering dependence for disassembly output, and the large surface where C3x/C4x/feature-level differences are encoded only by flags.
