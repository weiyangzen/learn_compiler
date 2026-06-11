# Research: sources/bpf-next/arch/mips/jazz/jazzdma.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/jazz/jazzdma.c`
- Purpose: Jazz R4030 virtual DMA translation and Linux `dma_map_ops` implementation.
- Important symbols: `vdma_init`, `vdma_alloc/free`, `vdma_phys2log/log2phys`, channel control helpers, and exported `jazz_dma_ops`.
- Dependencies/integration: uses an uncached software translation table programmed into R4030 registers; bridges platform DMA hardware to generic DMA API.
- Risks/study notes: allocation uses a simple first-fit page-table allocator with limited bounds; `map_sg` has partial-failure risk because already-mapped entries are not unwound in the visible code.
