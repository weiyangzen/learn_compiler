# Research: sources/binutils-gdb/gas/testsuite/gas/i386/pcrel.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/pcrel.s`
Purpose: relocation-expression test for 32-bit PC-relative branches/jumps involving absolute, external, weak, common, local, global, and data symbols before and after `.org`. Important symbols/config: `abs`, `abs2`, `loc/loc2`, `glob/glob2`, `data/data2`, extern `ext`, weak `weak`, common `comm`; integration role: validates branch relocation selection and symbol-difference expression handling; risks/study notes: the `.org 0x100` and late symbol definitions are critical to the relocation math.
