# Research: sources/bpf-next/arch/powerpc/kernel/pci_64.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pci_64.c`
- Purpose: 64-bit PowerPC PCI initialization plus PHB I/O space mapping/unmapping and 64-bit-specific `pciconfig_iobase` behavior.
- Important symbols/config: `pcibios_init()`, `pcibios_map_phb_io_space()`, `pcibios_map_io_space()`, `pcibios_unmap_io_space()`, `ioremap_phb()`, syscall `pciconfig_iobase`.
- Dependencies: vmalloc/ioremap infrastructure, common PCI code, OF machine compatibility checks (special MacRISC4 AGP hack), optional NUMA `pcibus_to_node()`.
- Integration role: maps host bridge I/O windows into kernel virtual space before or during scan, enables PCI domains by default, then delegates scan/resource handling to common code.
- Risks: PHB I/O mapping assumes page-aligned physical ranges after explicit alignment adjustment; partial bridge hot-unmap on Book3S64 only flushes hash mappings, not full page-table teardown.
- Study notes: the major difference from 32-bit is explicit virtual mapping of PHB I/O windows and always-on domain support.
