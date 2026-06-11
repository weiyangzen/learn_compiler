# Research: sources/binutils-gdb/sim/testsuite/bfin/test-dma.h

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/test-dma.h`
Defines packed ABI-visible C layouts for DMA descriptors and DMA MMR blocks: `struct bfin_dmasg` and `struct bfin_dma`, using `BFIN_MMR_16` padding fields to match 16-bit register spacing. This is binary-tooling relevant because any simulator, headers, or test code using DMA register images depends on exact field order, width, and packing.
