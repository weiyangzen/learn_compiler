# Research: sources/binutils-gdb/sim/testsuite/bfin/issue140.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue140.S`
Purpose: verify that multiplying `-32768 * -32768` sets the expected overflow/saturation flags. The file only checks `ASTAT == (_VS|_V|_V_COPY)` after `R4 = R6.L * R1.H`, so its focus is flags, not the numeric result. It is a compact overflow regression.
