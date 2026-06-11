# Research: sources/binutils-gdb/sim/testsuite/cris/c/sysctl2.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sysctl2.c`
Unsupported `_sysctl` test using `name={99,99}` and expecting simulator “Unimplemented _sysctl syscall” output or `ENOSYS`. Study point: unlike `sysctl1.c`, the failure is semantic, not bad-pointer validation.
