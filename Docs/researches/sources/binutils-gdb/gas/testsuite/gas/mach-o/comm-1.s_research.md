# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/comm-1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/comm-1.s`
Mach-O `.comm` syntax acceptance test covering whitespace variants and explicit alignment arguments from omitted through `15`. It has no code symbols, only common declarations like `noalign`, `bar`, and `hugearray`. Study note: this is a parser/attribute test, not a linker-behavior test.
