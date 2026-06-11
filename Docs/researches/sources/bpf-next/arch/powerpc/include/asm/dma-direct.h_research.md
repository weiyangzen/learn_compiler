# Research: sources/bpf-next/arch/powerpc/include/asm/dma-direct.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dma-direct.h`
Purpose: direct DMA address translation helpers using the per-device DMA offset. It implements the arch half of direct-mapped DMA.
Key symbols/config: `phys_to_dma()`, `dma_to_phys()`, dependency on `dev->archdata.dma_offset`.
Integration/risk/study: Extremely small, but correctness depends on `dev_archdata` initialization elsewhere.
