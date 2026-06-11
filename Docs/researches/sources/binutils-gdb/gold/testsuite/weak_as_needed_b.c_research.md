# Research: sources/binutils-gdb/gold/testsuite/weak_as_needed_b.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_as_needed_b.c`
- Purpose: shared library `b` defining versioned `bar@v1`/`bar@@v2` and `baz`.
- Symbols/config: `.symver` aliases `bar_v1/bar_v2`. Integration: candidate provider that should end up not needed. Risk/study: stdout strings distinguish which DSO would have been retained.
