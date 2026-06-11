# Research: sources/bpf-next/drivers/dma/hsu/pci.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/hsu/pci.c`
PCI wrapper for HSU DMA, responsible for BAR mapping, IRQ hookup, device-ID matching, and delegation to the reusable core in `hsu.c`. `hsu_pci_irq()` reads the shared interrupt-status bitmap and dispatches per-channel handling via exported core helpers; `hsu_pci_probe()` sets up DMA masks, allocates IRQ vectors, fills `hsu_dma_chip`, calls `hsu_dma_probe()`, and requests the IRQ. Integration role is clean separation between bus transport and DMA core. Risk/study note: the Merrifield/Tangier quirk disables the IRQ entirely for one device ID, so functional expectations depend on a paired UART driver handling the shared line.
