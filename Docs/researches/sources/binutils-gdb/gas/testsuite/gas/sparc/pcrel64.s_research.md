# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/pcrel64.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pcrel64.s`
Purpose: 64-bit extension of `pcrel.s`. Important symbols/config: adds `.xword` plus `%r_disp64` cases alongside `%r_disp32/16/8`. Dependencies/integration: sparc64 relocation emission in both aligned and unaligned data contexts. Risks/study notes: mixed 32/64-bit relocations in one file help catch width-specific regressions.
