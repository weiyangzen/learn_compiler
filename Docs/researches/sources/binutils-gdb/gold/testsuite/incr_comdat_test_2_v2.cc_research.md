# Research: sources/binutils-gdb/gold/testsuite/incr_comdat_test_2_v2.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/incr_comdat_test_2_v2.cc`
Purpose: version 2 of the companion object with only one semantic delta: `a.sum(9)`. Integration is to verify incremental update rewrites the changed body while maintaining comdat/static correctness. Risk/study: tiny source diffs make it easy to compare behavior across versions.
