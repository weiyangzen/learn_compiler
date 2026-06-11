# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb-b-bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb-b-bad.s`
Negative/extreme-range Thumb branch test with carefully chosen backward/forward displacements and a large `.space` gap between labels `f` and `g`. The comments describe historic sign/forward-backward misassembly bugs, so this file specifically guards branch-offset direction and range calculations.
