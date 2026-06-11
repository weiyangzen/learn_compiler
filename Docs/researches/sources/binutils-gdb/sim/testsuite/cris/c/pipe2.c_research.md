# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe2.c`
Multi-thread-ish pipe buffer test using `clone` with shared VM/files: child writes one byte, then a large block; parent reads two bytes and closes the read end before `waitpid`. Important symbols are global `pip`, `pipemax`, and `process`; key study point is simulator-specific assumptions about partial large writes and ignored `SIGPIPE`.
