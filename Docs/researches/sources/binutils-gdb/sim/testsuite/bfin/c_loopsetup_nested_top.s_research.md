# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_top.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_top.s`
Tests nesting with shared or overlapping top labels rather than shared bottoms. Sequences like `LSETUP ( start3 , end3 )` and `LSETUP ( start3 , end4 )` check how the hardware loop controller prioritizes simultaneous start addresses. This is useful integration coverage for decoder/loop state interactions; study it by marking which instructions belong to one loop versus both.
