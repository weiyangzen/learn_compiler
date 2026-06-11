# Research: sources/bpf-next/arch/mips/lib/iomap-pci.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/iomap-pci.c`
Purpose: legacy PCI iomap helpers for MIPS.

Important symbols/configuration: `__pci_ioport_map()` derives a port-mapped I/O cookie from `pci_controller->io_map_base`, warning and patching up if unset; `pci_iounmap()` only calls `iounmap()` for addresses outside the controller’s I/O window.

Dependencies/integration: only built under `CONFIG_PCI_DRIVERS_LEGACY`; ties Linux PCI APIs to MIPS host-controller bookkeeping.

Risks: continuing with missing `io_map_base` is explicitly a stopgap; multi-domain PCI panics to avoid corruption.

Study notes: the subtlety is that not every `pci_iounmap()` should unmap.
