# Research: sources/bpf-next/arch/arm/include/asm/pci.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/pci.h`
Purpose: ARM PCI arch hooks and exported minima. Key symbols/config: `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses()`, optional `pci_proc_domain()`, `HAVE_PCI_MMAP`, and `pcibios_report_status()`. Dependencies/integration: depends on machine PCI support via `asm/mach/pci.h`. Risks/study notes: thin wrapper layer; real policy is platform code.
