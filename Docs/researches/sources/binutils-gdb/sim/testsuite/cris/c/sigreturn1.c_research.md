# Research: sources/binutils-gdb/sim/testsuite/cris/c/sigreturn1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sigreturn1.c`
Direct spurious `sigreturn` syscall with dummy args; expects simulator abort or `ENOSYS`. Role is validating no fake signal-handler frame is accepted.
