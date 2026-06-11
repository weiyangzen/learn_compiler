# Research: sources/binutils-gdb/gas/testsuite/gas/mips/noat-1.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-1.s`
Tests `lw/sw` with maximum signed 16-bit displacements under `.set noat`. Purpose is to confirm these encodings still work without temporary `$at` synthesis when the offset fits directly.
