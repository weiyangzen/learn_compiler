# Research: sources/binutils-gdb/sim/testsuite/cris/c/sysctl1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sysctl1.c`
Direct `_sysctl` syscall test with a plausible `name` vector and invalid `oldval=(void*)-1`, expecting `EFAULT`. Important symbol is the locally redefined `__sysctl_args`; role is raw-ABI coverage without depending on missing headers.
