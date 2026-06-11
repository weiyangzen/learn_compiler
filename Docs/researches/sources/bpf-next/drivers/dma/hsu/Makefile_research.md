# Research: sources/bpf-next/drivers/dma/hsu/Makefile

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/hsu/Makefile`
Build wiring for the HSU DMA subtree. `CONFIG_HSU_DMA` builds `hsu.o` into `hsu_dma.o`, and `CONFIG_HSU_DMA_PCI` builds `pci.o` into `hsu_dma_pci.o`. Integration role is straightforward separation of reusable core vs PCI transport binding. Risk is low; the main thing to note is the split mirrors the exported-symbol interface in `hsu.c`.
