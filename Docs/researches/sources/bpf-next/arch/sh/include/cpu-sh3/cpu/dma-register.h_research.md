# Research: sources/bpf-next/arch/sh/include/cpu-sh3/cpu/dma-register.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh3/cpu/dma-register.h`
- Purpose/key symbols: SH-3 DMAC transfer-size encoding metadata: CHCR TS masks/shifts, `DMAOR_INIT`, transfer-size enum, `TS_SHIFT`, and `TS_INDEX2VAL()`.
- Dependencies/integration/risks: Consumed by DMA drivers building CHCR fields and residue math. Risk is that enum index and shift tables must stay aligned.
