# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_vpool.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_vpool.s`
Extensive Thumb+NEON literal-pool coverage for `vldr` of `s` and `d` registers from many constants, with alignment-sensitive pools, padding reuse, entry sharing, and mixed 4-byte/8-byte pool entries. This is a pool-allocation and constant-dedup stress test; study notes should focus on pool alignment, slot reuse, and value aliasing rules documented in the comments.
