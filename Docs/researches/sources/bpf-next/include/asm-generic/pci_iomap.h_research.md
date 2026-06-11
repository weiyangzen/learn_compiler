# Research: sources/bpf-next/include/asm-generic/pci_iomap.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/pci_iomap.h`
- Purpose: declarations/fallbacks for mapping PCI BARs and I/O ports.
- Key symbols/config: `pci_iomap*`, `pci_iounmap`, `__pci_ioport_map`; behavior varies with `CONFIG_PCI`, `CONFIG_GENERIC_PCI_IOMAP`, `CONFIG_NO_GENERIC_PCI_IOPORT_MAP`, `CONFIG_HAS_IOPORT_MAP`.
- Dependencies/integration: bridge between PCI resources and generic I/O access APIs.
- Risks/study notes: non-PCI generic fallback returns `NULL`, so callers must handle mapping failure cleanly.
