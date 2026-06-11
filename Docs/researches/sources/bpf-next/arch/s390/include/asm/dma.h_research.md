# Research: sources/bpf-next/arch/s390/include/asm/dma.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/dma.h`
Purpose/role: s390-specific `MAX_DMA_ADDRESS` definition. The comment clarifies that on s390 this constant is really about the 2GB memory-zone split, not hardware DMA capability.

Integration/study note: this is a compatibility/header contract point for generic MM code.
