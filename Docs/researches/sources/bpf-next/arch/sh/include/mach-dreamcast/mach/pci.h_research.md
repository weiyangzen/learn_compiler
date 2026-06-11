# Research: sources/bpf-next/arch/sh/include/mach-dreamcast/mach/pci.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-dreamcast/mach/pci.h`
GAPSPCI register-space and DMA-space definitions for Dreamcast expansion PCI, with `GAPSPCI_IRQ` tied to `HW_EVENT_EXTERNAL` from `sysasic.h` and an extern `gapspci_pci_ops`. Integration is the Dreamcast PCI host glue; all addresses are fixed platform MMIO constants.
