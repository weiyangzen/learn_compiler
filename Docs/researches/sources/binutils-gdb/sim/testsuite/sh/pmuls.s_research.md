# Research: sources/binutils-gdb/sim/testsuite/sh/pmuls.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/pmuls.s`
Purpose: tests DSP packed multiply-signed `pmuls`. Important note is in the comment: `2 x 2 = 8 (?)`, explicitly documenting surprising architecture semantics used by the test, with operands shifted into the packed format by `shll16`. Risk: this is semantically non-obvious, so simulator changes should be checked against architecture docs before treating failures as test bugs.
