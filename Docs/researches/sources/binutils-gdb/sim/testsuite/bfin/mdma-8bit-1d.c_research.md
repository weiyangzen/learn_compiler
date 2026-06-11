# Research: sources/binutils-gdb/sim/testsuite/bfin/mdma-8bit-1d.c

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/mdma-8bit-1d.c`
- Purpose/integration: forward 8-bit MDMA copy wrapper.
- Key mechanics: invokes `_mdma_memcpy(dst, src, size, 1)` over `S0/D0`.
- Dependencies/risks/study notes: simplest MDMA variant; if this fails, the issue is likely in shared setup logic, not stride polarity.
