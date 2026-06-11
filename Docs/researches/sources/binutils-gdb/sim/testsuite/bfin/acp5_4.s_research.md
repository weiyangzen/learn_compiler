# Research: sources/binutils-gdb/sim/testsuite/bfin/acp5_4.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/acp5_4.s`
Purpose: Tests whether `RND` sets `AZ` correctly across zero/non-zero and overflow scenarios. Key items: several `R0 -> R1.L = R0 (RND)` cases and post-read of `AZ` through `CC`. Integration role: rounding flag regression. Risks/study notes: comments describe intended behavior; useful when `RND` result is right but flags are wrong.
