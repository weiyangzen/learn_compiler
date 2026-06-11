# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-xmm.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-xmm.c`
Source that triggers a variadic-function prologue saving XMM argument registers. Important symbols are global volatile `v` and `fail`, `func(int i, ...)`, `marker`, and `main`; execution calls `func(1)`, sets `fail = 1`, then hits `marker`. Integration role is to generate a prologue where saving `%xmm0`..`%xmm7` is conditional on `%al`, exercising GDB prologue analysis around varargs SSE save areas. Study note: the function body is trivial; the prologue shape is the point.
