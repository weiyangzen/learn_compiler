# Research: sources/bpf-next/include/dt-bindings/dma/fsl-edma.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/fsl-edma.h`
Purpose: flags for Freescale/NXP eDMA channel configuration. Important symbols are `FSL_EDMA_RX`, `FSL_EDMA_REMOTE`, `FSL_EDMA_MULTI_FIFO`, `FSL_EDMA_EVEN_CH`, and `FSL_EDMA_ODD_CH`. Dependencies/integration: DT clients combine these bits in channel specifiers to request receive mode, remote DMA behavior, contiguous FIFO treatment, or parity-constrained channels. Risks/study notes: several flags are mutually constraining in practice (`EVEN_CH` vs `ODD_CH`); the header does not enforce exclusivity.
