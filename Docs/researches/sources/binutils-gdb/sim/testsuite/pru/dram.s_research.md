# Research: sources/binutils-gdb/sim/testsuite/pru/dram.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/dram.s`
Purpose: exercises PRU DRAM/data-memory operations and block register helpers: `fill`, `zero`, `lbbo`, and `sbbo`. Important symbols are `testarray` data, `r20`-`r23` as load/store targets, and the `F:` fail label used for byte-precise assertions after partial loads and stores; it depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc). Risks/study: partial-length `lbbo` expectations are subtle, especially “should not have been loaded” bytes and cross-register spillover, so this is a good reference for simulator byte-lane semantics.
