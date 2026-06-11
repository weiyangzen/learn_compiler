# Research: sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-none-function.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-call-none-function.s`
Purpose: `_start` calls `bar` located far away in `.foo` without a function type. It tests whether ld still inserts a long-call veneer for non-function symbols used as call targets.
