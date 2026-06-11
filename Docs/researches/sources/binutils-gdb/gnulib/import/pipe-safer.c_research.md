# Research: sources/binutils-gdb/gnulib/import/pipe-safer.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/pipe-safer.c`
Purpose: `pipe_safer` wraps `pipe` and then runs each returned fd through `fd_safer` so descriptors 0/1/2 are not accidentally reused. Dependency is `"unistd-safer.h"` plus `close`/`errno`. Integration role: defensive fd-allocation helper for process-spawning or stdio-sensitive code; study note: if sanitizing one end fails, it closes the other and preserves the failure errno.
