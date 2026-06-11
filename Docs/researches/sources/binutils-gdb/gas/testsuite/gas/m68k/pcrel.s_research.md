# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/pcrel.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/pcrel.s`
Comprehensive PC-relative testbed: `moveml`, `lea`, `bsr` variants, explicit size-qualified displacements `:b/:w/:l`, manual `-.-2` correction forms, undefined references, and boundary values around 8-bit and 16-bit ranges. It depends on both operand parsing and relocation/range selection. Risk is high brittleness around exact PC-bias rules, so this file is a key study source for how GAS expects m68k PC-relative expressions to be written.
