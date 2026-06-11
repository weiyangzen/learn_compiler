# Research: sources/bpf-next/include/asm-generic/pci.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/pci.h`
- Purpose: generic PCI arch policy defaults.
- Key symbols: `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses()`, `ARCH_GENERIC_PCI_MMAP_RESOURCE`, optional `pci_proc_domain()`.
- Dependencies/integration: consumed by PCI core and `/proc` rendering.
- Risks/study notes: default “assign all busses” assumes firmware may not initialize PCI; arches/bootloaders can override.
