# Research: sources/binutils-gdb/sim/testsuite/bfin/mdma-32bit-1d-neg-count.c

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/mdma-32bit-1d-neg-count.c`
- Purpose/integration: MDMA memory-copy test wrapper for 32-bit transfers with negative stride/count semantics on BF537 operating-mode sim.
- Key mechanics: binds source/destination DMA register blocks to `MDMA_S1_*`/`MDMA_D1_*`, then implements `mdma_memcpy` by starting at `dst+size-4` and `src+size-4` with `mod=-4`.
- Dependencies/risks/study notes: depends on `test.h` and `mdma-skel.h`; specifically verifies reverse-direction DMA addressing, so off-by-one/end-pointer bugs should show here.
