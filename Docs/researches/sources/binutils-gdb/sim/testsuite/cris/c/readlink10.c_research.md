# Research: sources/binutils-gdb/sim/testsuite/cris/c/readlink10.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/readlink10.c`
Bad-buffer test for simulator-provided `/proc/42/exe`: `readlink(..., NULL, 4096)` must fail with `EFAULT`. Role is pure argument-validation coverage.
