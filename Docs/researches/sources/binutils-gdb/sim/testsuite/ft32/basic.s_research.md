# Research: sources/binutils-gdb/sim/testsuite/ft32/basic.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/ft32/basic.s`
Comprehensive FT32 ISA regression covering constants, memory loads/stores, stack ops, shifts/rotates, branches/calls, bitfield ops, literals, comparisons, recursive calls, string/memory builtins, atomic exchange, and PM write-port behavior. Important dependencies are `EXPECT`/`PASS` from `testutils.inc`; this is the central study file for FT32 semantics, with many architecture-specific corner cases embedded.
