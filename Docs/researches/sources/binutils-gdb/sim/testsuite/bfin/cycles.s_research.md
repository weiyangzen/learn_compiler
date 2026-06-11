# Research: sources/binutils-gdb/sim/testsuite/bfin/cycles.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cycles.s`
This file tests the `CYCLES`/`CYCLES2` special registers. It verifies `CYCLES` starts “small” after reset, `CYCLES2` initially preserves the explicitly written value, and that writing `CYCLES2` later does not take effect until `CYCLES` is read and reloads the shadow. Integration-wise it is simulator-specific special-register behavior coverage.
