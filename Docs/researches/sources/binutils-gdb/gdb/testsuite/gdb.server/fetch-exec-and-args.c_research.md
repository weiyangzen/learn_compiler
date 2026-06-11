# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/fetch-exec-and-args.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/fetch-exec-and-args.c`
Server-side duplicate of the replay args test: exposes `argc`/`argv`, marks a breakpoint via `global_counter = 0`, then nulls the arguments. Integration is remote fetching of exec path and arguments early in process lifetime.
