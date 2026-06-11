# Research: sources/bpf-next/include/sound/spear_dma.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/spear_dma.h`
Purpose: tiny platform-data carrier for SPEAr DMA slave configuration. It exposes `spear_dma_data` with opaque data pointer, DMA address, max burst, and bus width; depends on DMAEngine types. Integration role is straightforward: board/platform code passes these fields into audio drivers.
