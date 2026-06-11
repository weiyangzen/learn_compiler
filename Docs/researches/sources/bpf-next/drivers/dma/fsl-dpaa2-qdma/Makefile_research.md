# Research: sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/Makefile

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/Makefile`
- Purpose: build glue for the DPAA2 qDMA subsystem.
- Important symbols: `obj-$(CONFIG_FSL_DPAA2_QDMA) += dpaa2-qdma.o dpdmai.o`.
- Dependencies/integration: links both the dmaengine frontend (`dpaa2-qdma.o`) and the MC command wrapper layer (`dpdmai.o`) into the feature.
- Study notes: `dpaa2-qdma.h` is shared private header; there is no separate library object.
