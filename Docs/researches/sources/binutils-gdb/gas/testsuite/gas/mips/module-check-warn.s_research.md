# Research: sources/binutils-gdb/gas/testsuite/gas/mips/module-check-warn.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-check-warn.s`
Uses `.module mips1` then `.module fp=64` before assembling `add.s`. This is a module-directive consistency/warning test: the combination should provoke a diagnostic policy check rather than just encode instructions.
