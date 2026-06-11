# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig8.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig8.c`
Single-thread ignored-signal test: sets `SIGALRM` to `SIG_IGN`, raises it, and still expects simulator termination because single-thread signal support is intentionally incomplete. Role is documenting simulator limitation.
