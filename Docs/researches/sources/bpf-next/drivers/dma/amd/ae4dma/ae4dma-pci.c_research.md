# Research: sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma-pci.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma-pci.c`
- Purpose: PCI transport layer for AE4DMA; probe enables the device, maps BARs, prefers MSI-X then falls back to MSI, sets DMA mask, tags `pt->ver = AE4_DMA_VERSION`, and invokes `ae4_core_init()`.
- Dependencies/integration: uses managed PCI helpers (`pcim_*`) and AE4 core state from `ae4dma.h`; removal only tears down work and IRQ-vector allocation because lower resources are managed. Risks/study notes: fallback MSI duplicates one IRQ across all queue slots, `dma_set_mask_and_coherent()` is called without checking its return value, and vector negotiation uses the full `MAX_AE4_HW_QUEUES` table width as the MSI-X target.
