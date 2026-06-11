# Research: sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-2.s`
Purpose: simpler nomacro warning test for `la` against a later global and a local symbol, including delay-slot occurrences after `jr`. Study note: `late_global` is referenced before declaration while `local` is immediately available, so this isolates symbol-resolution timing effects.
