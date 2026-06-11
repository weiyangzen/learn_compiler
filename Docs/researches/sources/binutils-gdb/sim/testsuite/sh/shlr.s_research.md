# Research: sources/binutils-gdb/sim/testsuite/sh/shlr.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/shlr.s`
Purpose: tests logical right shift `shlr`, including shifting bits into the T flag. Important symbols are the transition from `192` down to `0`, plus branch checks after shifting out `1` bits. Integration role is one of the few visible scalar tests that directly validates T-bit update on shifts.
