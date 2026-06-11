# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-3c.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3c.c`
TLS analogue of same-TU hidden size relocation. It defines hidden TLS `bar[10]` and exports `bar_size` via `bar@SIZE`. Integration is local TLS size-symbol coverage. Risk/study: useful for separating TLS/non-TLS issues from cross-object issues.
