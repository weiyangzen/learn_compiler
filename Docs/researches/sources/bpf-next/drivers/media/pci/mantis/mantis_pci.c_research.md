# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_pci.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_pci.c`
- **Purpose/integration:** Low-level PCI/MMIO/IRQ bring-up and teardown for Mantis. `mantis_pci_init()` enables the device, requires 32-bit coherent DMA, requests/maps BAR0, registers the shared IRQ, and stores drvdata; `mantis_pci_exit()` reverses that.
- **Risks/study notes:** This file is the hardware ownership boundary; everything above assumes `mantis->mmio` and IRQ registration succeed. `mantis->mantis_addr` is printed but never initialized in the visible code, so the log field is likely stale/unhelpful.
