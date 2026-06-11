# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig10.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig10.c`
Threaded fatal-signal policy test: attempts to ignore `SIGKILL`, starts a pthread, then sends `SIGKILL` to self and expects simulator termination output. Role is multi-thread non-ignorable-signal handling.
