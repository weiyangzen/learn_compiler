# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-merge-lo16.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-merge-lo16.s`
Builds huge mergeable string section, defines `g`, then emits paired `%hi/%lo(g)` references where two `addiu` use the same LO16. Role is testing LO16 relocation merging and carry handling in merged sections. Risk: very large merge section offsets.
