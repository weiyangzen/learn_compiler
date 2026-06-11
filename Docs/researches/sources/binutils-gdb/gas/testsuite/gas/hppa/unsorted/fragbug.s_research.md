# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/fragbug.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/fragbug.s`
Single-instruction HPPA input: `.code` plus `nop`. Its role is likely to reproduce a fragment-management corner case with the smallest possible code section; there are no dependencies, and the only real study point is that even trivial inputs can expose frag bookkeeping bugs.
