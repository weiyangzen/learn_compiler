# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/new-ui-mi-sync.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/new-ui-mi-sync.c`
Long-sleep target for MI synchronization tests involving a second UI. `main` just calls `sleep(180)`, so the inferior stays alive and idle. Depends on `<unistd.h>`. Risk/study: timing-based tests can be slow or flaky if harnesses do not interrupt promptly.
