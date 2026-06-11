# Research: sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.h

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpaa2-qdma.h`
- Purpose: private ABI for DPAA2 qDMA descriptors, channel/engine state, and per-priority DPIO binding state.
- Important symbols: `struct dpaa2_qdma_sd_d`, `struct dpaa2_qdma_chan`, `struct dpaa2_qdma_comp`, `struct dpaa2_qdma_engine`, `struct dpaa2_qdma_priv`, plus QDMA FD/FL command macros like `QDMA_SD_CMD_RDTTYPE_COHERENT`.
- Dependencies/integration: couples the frontend to `dpdmai.h`, DPAA2 frame descriptor types, virt-dma, IOMMU/MC portal state, and SoC-specific write-transaction fixup via `soc_fixup_tuning`.
- Risks/study notes: packed bitfields in `struct dpaa2_qdma_sd_d` are hardware-format sensitive. `NUM_CH` is fixed at 8 in the engine array, so scaling is compile-time, unlike several other DMA drivers here.
