# Research: sources/binutils-gdb/sim/testsuite/bfin/link.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/link.s`
Purpose: fuller `LINK`/`UNLINK` validation with known `FP` and `RETS` values. It checks that `LINK 0` pushes both values, makes `FP == SP`, and that `UNLINK` restores `SP`, `RETS`, and `FP` exactly from the stack. Integration role: core subroutine frame semantics, not just stack delta arithmetic.
