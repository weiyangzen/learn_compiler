# Research: sources/bpf-next/arch/sparc/kernel/leon_pci.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/leon_pci.c`
Purpose: common LEON host-bridge helper that instantiates a root PCI bus from bridge-specific resource descriptors and ops. Main symbol is `leon_pci_init()`, which allocates `pci_host_bridge`, adds I/O, MEM, and bus-number resources, scans the root bus, assigns resources, and registers discovered devices. Dependencies are bridge-specific `struct leon_pci_info`, generic PCI host bridge APIs, and platform device parentage. Integration role: thin shared layer used by GRPCI1/GRPCI2 drivers after they compute mappings and IRQ routing. Risk/study note: all policy about windows, config access, and interrupt topology lives in the GRPCI drivers; this file is just the final generic PCI core handoff.
