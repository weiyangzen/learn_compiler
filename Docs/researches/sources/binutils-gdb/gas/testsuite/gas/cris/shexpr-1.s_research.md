# Research: sources/binutils-gdb/gas/testsuite/gas/cris/shexpr-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/shexpr-1.s`
Purpose: regression for a shifted/compound expression that previously lost a bit. The whole payload is one `move.d ((0x17<<23)+((0xfede4194/8192)<<4)+8),r6`. Integration role: arithmetic-expression folding correctness.
