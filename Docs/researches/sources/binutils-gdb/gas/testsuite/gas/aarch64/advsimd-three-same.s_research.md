# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-three-same.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-three-same.s`
Positive coverage for “three same” AdvSIMD operations, spanning arithmetic, comparisons, logical ops, pairwise ops, multiply/accumulate, saturating/rounding shifts, and min/max over all supported element shapes. Important symbols are the raw mnemonics plus systematic use of `v0`/`v31` to stress operand field placement; it integrates as encoding regression coverage, with risk concentrated in duplication-heavy hand expansion that can hide omitted op/type combinations.
