# Research: sources/bpf-next/arch/alpha/include/asm/pci.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/pci.h`
Purpose: Alpha PCI host-controller representation and arch PCI helpers. Key symbols: `struct pci_controller`, `pcibios_assign_all_busses()`, `PCIBIOS_MIN_IO/MEM`, `pci_domain_nr()`, `pci_proc_domain()`, `isa_bridge`, legacy mmap/read/write declarations. Depends on `alpha_mv`, DMA/IOMMU types, and PCI core types. Role: ties Alpha hose/topology concepts into the generic PCI subsystem. Risks/study: user-visible hose base reporting distinguishes sparse vs dense mappings and preserves legacy userspace expectations.
