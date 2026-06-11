# Research: sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpdmai.h

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpdmai.h`
- Purpose: public-ish private header defining DPDMAI firmware protocol constants, queue config structs, and wrapper prototypes.
- Important symbols: version constants `DPDMAI_VER_MAJOR/MINOR`, command IDs `DPDMAI_CMDID_*`, queue option bits, `struct dpdmai_attr`, `struct dpdmai_rx_queue_cfg`, `struct dpdmai_rx_queue_attr`.
- Dependencies/integration: consumed by both the MC wrapper implementation and the qDMA frontend; its enums/structs mirror MC object semantics rather than Linux dmaengine abstractions.
- Study notes: priority/queue counts are small and fixed (`DPDMAI_PRIO_NUM`, `DPDMAI_MAX_QUEUE_NUM`), so callers should not assume arbitrary queue topology.
