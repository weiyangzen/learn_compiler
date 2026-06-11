# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_dma.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_dma.h`
- **Purpose/integration:** Public DMA API for the rest of the Mantis driver: init/exit, start/stop, and the bottom-half worker entrypoint `mantis_dma_xfer()`.
- **Risks/study notes:** Thin declaration-only header; the real contract is in `mantis_dma.c` plus `mantis_pci` fields (`buf_cpu`, `risc_cpu`, `bh_work`, block indices).
