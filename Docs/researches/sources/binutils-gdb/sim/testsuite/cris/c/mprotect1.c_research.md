# Research: sources/binutils-gdb/sim/testsuite/cris/c/mprotect1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/mprotect1.c`
Negative test for unsupported `mprotect`: it expects simulator-side diagnostic output (`#xerror`) but also tolerates runtime `ENOSYS`. Important config is the expected stdout/stderr transcript in comments; role is simulator error-path coverage rather than libc behavior.
