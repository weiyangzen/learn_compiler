# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sme2-bad-1.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sme2-bad-1.s`
Negative test for SME2 BFloat16 tuple instructions (`bfmax`, `bfmaxnm`, `bfmin`, `bfminnm`, `bfclamp`). It injects width mismatches, malformed tuple bounds, wrong scalar element types, and bad multiple-vector tuple combinations to verify strict typing and grouping rules. Study note: the bad cases show that these SME2 tuple forms are narrower and more constrained than the superficially similar SVE2 scalar-vector BF16 operations.
