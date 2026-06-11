# Research: sources/binutils-gdb/gold/testsuite/weak_as_needed_c.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_as_needed_c.c`
- Purpose: shared library `c` defining the same versioned `bar` symbols plus required `t4`.
- Symbols/config: `.symver` aliases and `t4()`. Integration: because `t4` is needed, this DSO must be retained and should also satisfy the weak `bar`. Risk/study: test demonstrates rebinding from a dropped DSO to a retained one.
