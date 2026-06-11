# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe4.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe4.c`
Corner-case pipe errno test: wrong-end write/read must yield `EBADF`, writing after read-end close with `SIGPIPE` ignored must yield `EPIPE`. Important config is runtime suppression of `SIGPIPE`; role is direct errno semantics checking.
