# Research: sources/binutils-gdb/sim/testsuite/bfin/mdma-32bit-1d.c

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/mdma-32bit-1d.c`
- Purpose/integration: forward 32-bit MDMA copy wrapper using channel pair `S0/D0`.
- Key mechanics: minimal `mdma_memcpy` shim that delegates to `_mdma_memcpy(dst, src, size, 4)`.
- Dependencies/risks/study notes: relies almost entirely on `mdma-skel.h`; good baseline before debugging negative-stride or 8-bit variants.
