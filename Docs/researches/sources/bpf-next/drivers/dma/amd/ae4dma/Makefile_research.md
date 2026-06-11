# Research: sources/bpf-next/drivers/dma/amd/ae4dma/Makefile

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ae4dma/Makefile`
- Purpose: AE4DMA object composition; `ae4dma.o` is built from `ae4dma-dev.o` and conditionally `ae4dma-pci.o`.
- Dependencies/integration: shows AE4’s visible implementation split between generic core/queue code and PCI bootstrap. Risks/study notes: no non-PCI transport object is present in this subset, so practical deployment appears PCI-only.
