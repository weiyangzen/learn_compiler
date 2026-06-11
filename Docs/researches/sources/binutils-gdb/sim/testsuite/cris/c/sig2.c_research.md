# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig2.c`
Like `sig1.c` but using explicit `sigaction` with `SA_SIGINFO`; it only asserts installation succeeds. Study note: the handler aborts if run, so any unexpected delivery would expose a simulator bug.
