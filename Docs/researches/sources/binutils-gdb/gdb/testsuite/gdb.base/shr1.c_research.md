# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shr1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shr1.c`
Purpose: shared-library companion providing globals and callable functions. It defines globals `sg`, `sgi`, static `sgs`, function `shr1` with nested-scope locals and a printed static address, plus `structarg`/`pstructarg`; depends on `ss.h` and `stdio.h`. Risk/study note: local shadowing and static/global mixtures are there to exercise symbol lookup in DSOs.
