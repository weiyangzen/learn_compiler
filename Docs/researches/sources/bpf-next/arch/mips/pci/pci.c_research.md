# Research: sources/bpf-next/arch/mips/pci/pci.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci.c`
Purpose: generic arch-wide PCI helpers not tied to legacy vs generic host implementation. Key symbols: exported `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_set_cache_line_size()`, and `pci_resource_to_user()`. Dependencies: cacheline query helpers from MIPS CPU info and generic PCI core globals. Integration role: initializes default PCI cache line size at boot and translates BAR resources for userspace. Risks/study notes: cacheline init `BUG_ON(!lsize)` assumes cache hierarchy query always succeeds.
