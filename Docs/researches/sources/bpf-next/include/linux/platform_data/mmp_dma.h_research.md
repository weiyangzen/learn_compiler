# Research: sources/bpf-next/include/linux/platform_data/mmp_dma.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmp_dma.h`
Purpose: Marvell MMP DMA controller platform data. Key symbols: `struct mmp_dma_platdata { dma_channels, nb_requestors, slave_map_cnt, *slave_map }`. Integration role is sizing the DMA engine and wiring static slave mappings. Risks/study: requestor count and map count must align with actual controller topology.
