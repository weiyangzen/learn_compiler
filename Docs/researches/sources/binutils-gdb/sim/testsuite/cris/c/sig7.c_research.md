# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig7.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig7.c`
Unsupported `sigaction` case: configures a `SA_SIGINFO` action, calls `sigaction(SIGFPE, ...)`, and expects simulator abort or `ENOSYS`. Study note: this is specifically about `rt_sigaction`, not generic signal delivery.
