# Research: sources/binutils-gdb/sim/testsuite/bfin/mdma-skel.h

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/mdma-skel.h`
- Purpose/integration: shared MDMA test harness implementing `_mdma_memcpy` and a standalone `_start` stress loop.
- Key mechanics: computes `count` from `size` and `mod`, maps `abs(mod)` to `WDSIZE_*`, programs DMA MMRs through `struct bfin_dma *s/*d`, waits on `DMA_DONE`, and validates copies plus canary words with `memcmp`.
- Risks/study notes: `count = size >> (abs(mod) / 2)` is a compact but non-obvious width calculation; this header is the core integration point for all MDMA C tests and any register-model bug will surface here.
