# Research: sources/bpf-next/arch/sparc/lib/iomap.c

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/iomap.c`
Implements trivial sparc iomap interfaces. `ioport_map` returns the port number cast as an `__iomem` cookie, `ioport_unmap` is a no-op, and `pci_iounmap` is also a no-op under `CONFIG_PCI`. Integration is straightforward compatibility glue; risk is minimal because no real mapping state is maintained.
