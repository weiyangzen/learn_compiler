# Research: sources/binutils-gdb/gas/testsuite/gas/arm/t2-branch-global.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/t2-branch-global.s`
Single Thumb-2 branch to an absolute constant (`b 0x10`) under `.arch armv7`. The comment is the key: GAS must not relax/rewrite this as if it were a symbolic branch target.
