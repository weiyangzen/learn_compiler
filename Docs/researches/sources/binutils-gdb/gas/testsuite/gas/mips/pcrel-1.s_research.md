# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-1.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-1.s`
Classic `%hi(foo-.)` / `%lo(foo-.)` PC-relative expression test inside a function, with `foo` placed after an `0x8008` byte gap. Purpose is verifying split relocations on symbol-minus-dot expressions over a nontrivial distance.
