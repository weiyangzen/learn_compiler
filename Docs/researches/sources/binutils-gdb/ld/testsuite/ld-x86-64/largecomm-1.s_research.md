# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/largecomm-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/largecomm-1.s`
Purpose: combines data pointer `.dc.a foobar` with `.largecomm foobar,30,4`. Integration role is testing `largecomm` symbol handling and relocations to large common symbols. Risk/study note: common allocation semantics matter more than runtime.
