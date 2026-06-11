# Research: sources/elfutils/backends/mips_regs.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/mips_regs.c`
Purpose: names MIPS DWARF registers 0–71. Important symbols: `mips_register_info` covers integer registers `$0..$31`, `lo`, `hi`, `pc`, `bad`, `sr`, `cause`, FPRs `f0..f31`, `fsr`, and `fir`; dependencies are DWARF types and `system.h`. Integration role: presentation/type layer for MIPS state; risk is that register widths are hardcoded to 32-bit integer and 64-bit FP semantics regardless of ELF class.
