# Research: sources/bpf-next/arch/mips/loongson64/dma.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/dma.c`
Purpose: Loongson-64 DMA/node-ID address translation plus SWIOTLB setup. `phys_to_dma()` and `dma_to_phys()` encode/decode NUMA node bits using `node_id_offset`, and `plat_swiotlb_setup()` force-initializes SWIOTLB verbosely. Risk: correctness depends on `node_id_offset` being set by early bridge-specific config.
