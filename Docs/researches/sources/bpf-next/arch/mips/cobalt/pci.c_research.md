# Research: sources/bpf-next/arch/mips/cobalt/pci.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/pci.c`
- Purpose: registers the GT64xxx PCI host controller resources for Cobalt systems.
- Important symbols: `cobalt_mem_resource`, `cobalt_io_resource`, `cobalt_pci_controller`, `cobalt_pci_init`.
- Dependencies/config: only built with `CONFIG_PCI`; uses `gt64xxx_pci0_ops` and GT64120 address macros.
- Integration role: informs generic MIPS PCI code about Cobalt’s host bridge windows and I/O mapping.
- Risks: assumes one fixed controller and static windowing.
- Study notes: `io_offset` is negative GT base offset, while `io_map_base` is a CKSEG1 mapping of the bridge’s I/O aperture.
