# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sss-bp-on-user-bp.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sss-bp-on-user-bp.c`
Purpose: simple line-based breakpoint fixture. `main` mutates volatile `i` on successive lines, with a comment marking the intended breakpoint site. Study note: volatility keeps the writes materialized.
