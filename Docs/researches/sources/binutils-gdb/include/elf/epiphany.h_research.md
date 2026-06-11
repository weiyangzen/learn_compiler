# Research: sources/binutils-gdb/include/elf/epiphany.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/epiphany.h`
Purpose: Epiphany relocation enum with absolute, PC-relative, branch-immediate, and hi/lo address split forms. Important symbols are `R_EPIPHANY_{8,16,32}`, `*_PCREL`, `R_EPIPHANY_SIMM8/SIMM24/SIMM11`, `R_EPIPHANY_IMM11/IMM8`, and `HIGH/LOW`. Dependencies/integration: depends on `elf/reloc-macros.h`; used by Epiphany assembler/linker backends to tag instruction-field fixups. Risks/study notes: several relocations are semantic encodings of immediate field shape, not plain data width.
