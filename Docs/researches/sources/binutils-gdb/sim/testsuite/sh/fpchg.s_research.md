# Research: sources/binutils-gdb/sim/testsuite/sh/fpchg.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fpchg.s`
Purpose: validates `fpchg` toggling the FPSCR bank/format control bit `0x80000`. Important symbols are repeated `sts fpscr, r0` snapshots and preservation checks for GPR/FPR state. Integration role is control-register mutation rather than arithmetic behavior.
