# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-dma.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-dma.h`
- Purpose: exported DMA/MMU mapping API for IPU7 subsystems.
- Important symbols: `DMA_ATTR_RESERVE_REGION`, `struct ipu7_dma_mapping`, alloc/free/map/unmap/sync prototypes.
- Integration role: shared façade used by boot and ISYS runtime code.
- Risks: custom attribute `DMA_ATTR_RESERVE_REGION` uses bit 31 and therefore assumes no conflict with other attribute consumers in this context.
- Study notes: reserved-region mapping is used for special firmware code-address placement in non-secure mode.
