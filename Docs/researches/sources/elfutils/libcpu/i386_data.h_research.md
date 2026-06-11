# Research: sources/elfutils/libcpu/i386_data.h

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libcpu/i386_data.h`
Purpose: large helper header for x86/x86-64 operand decoding and textual formatting used by the table-driven disassembler. Important symbols/config: `struct instr_enc`, many `FCT_*` operand formatter functions, register tables, prefix helpers, and `$`-bearing function names enabled by build flags. Dependencies: compile-time macros from generated `*_dis.h`, `memory-access.h`, `libasm.h`, and `struct output_data` from `i386_disasm.c`. Integration role: shared formatting logic between generated decode tables and the runtime decoder. Risks/study notes: buffer accounting is manual and pervasive; many paths depend on subtle prefix bits and ModR/M/SIB interpretation, so it is a prime bug surface.
