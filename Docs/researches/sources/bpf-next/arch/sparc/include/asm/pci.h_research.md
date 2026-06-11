# Research: sources/bpf-next/arch/sparc/include/asm/pci.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pci.h`
Purpose: SPARC PCI arch glue, mostly policy macros and sparc64-only hooks. Key items are `pcibios_assign_all_busses()`, `PCI64_REQUIRED_MASK`, `PCI64_ADDR_BASE`, `pci_domain_nr()`, and mmap capability macros; it depends on generic PCI core types and, on sparc64, ties `/proc/bus/pci` mmap and framebuffer unmapped-area handling into the arch MM subsystem. Risk/study note: most behavior is compile-time and split by `CONFIG_SPARC64`, so wrong config assumptions would misread PCI domain numbering or user mmap support.
