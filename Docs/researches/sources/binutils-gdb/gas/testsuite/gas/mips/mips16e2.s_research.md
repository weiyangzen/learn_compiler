# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2.s`
Main MIPS16e2 corpus. Important structure comes from helper macros (`mem9pos`, `mem9neg`, `mem`, `alu*`, `bit`) that generate large boundary sets for GP-relative memory ops, LL/SC/cache/pref, immediate ALU ops, bitfield ops, moves, sync variants, `rdhwr`, interrupt enable/disable, and CP0 transfers. Integration role is broad backend coverage for MIPS16e2 encoding and diagnostics; study note: the macros are effectively a spec of valid operand ranges.
