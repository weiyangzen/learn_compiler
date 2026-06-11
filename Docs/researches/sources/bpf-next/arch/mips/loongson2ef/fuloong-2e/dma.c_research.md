# Research: sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/dma.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/dma.c`
Purpose: board DMA address translation hooks. `phys_to_dma()` ORs `0x80000000`, and `dma_to_phys()` masks it back off. Integration role is direct platform override for `dma-direct`; risk is that the mapping assumes a fixed 31-bit aliasing scheme.
