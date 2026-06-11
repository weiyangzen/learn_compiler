# Research: sources/binutils-gdb/opcodes/arc-ext-tbl.h

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/arc-ext-tbl.h`
- Purpose: macro-generated table fragment for ARC extension instruction definitions, especially QuarkSE/FP-related entries.
- Important symbols: common flag macros (`FLAGS_NONE`, `FLAGS_F`, `FLAGS_CC`, `FLAGS_CCF`), operand bundle macros (`ARG_32BIT_*`), generator macros `EXTINSN2OPF`, `EXTINSN2OP`, `EXTINSN3OP`, followed by concrete extension declarations such as `dsp_fp_flt2i`, `dsp_fp_i2flt`, `dsp_fp_sqrt`, `dsp_fp_div`, `dsp_fp_cmp`.
- Dependencies: expects opcode-encoding macros like `INSN2OP_*`, `MINSN2OP_*`, operand ids like `RA`, `RB`, `LIMM`, and CPU/class enums from ARC opcode headers.
- Integration role: compact source-generation layer for extension opcode table entries. It reduces boilerplate for families of related ARC extension encodings that share operand form permutations.
- Risks: macro expansion obscures the concrete rows produced, so debugging a bad decode requires mentally expanding many variants. A single macro mistake fans out across many synthetic opcode entries.
- Study notes: treat this as declarative table-generation, not procedural logic. The two/three-operand generator macros mirror the dynamic generation logic in `arc-ext.c` and show the expected operand-form explosion for ARC extension instructions.
