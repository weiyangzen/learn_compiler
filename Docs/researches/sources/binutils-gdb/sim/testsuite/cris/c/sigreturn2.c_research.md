# Research: sources/binutils-gdb/sim/testsuite/cris/c/sigreturn2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sigreturn2.c`
Threaded version of `sigreturn1.c`: creates a pthread before issuing the bogus syscall. Study note: behavior should remain “invalid sigreturn,” confirming no thread-specific relaxation.
