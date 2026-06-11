# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/dma.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/dma.c`
Purpose: Loongson2F-family DMA translation. `phys_to_dma()` still ORs `0x80000000`, but `dma_to_phys()` preserves addresses above `0x8fffffff` and otherwise masks to `0x0fffffff`, unlike 2E. Study note: this asymmetry hints at broader DMA window handling on 2F.
