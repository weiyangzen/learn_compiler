# Research: sources/bpf-next/arch/x86/include/asm/pci.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pci.h`
Defines x86 PCI platform data (`struct pci_sysdata`) and helpers for domains, MSI fwnodes, VMD detection, NUMA bus locality, minimum resource windows, and early init hooks. Depends on ACPI, MSI, NUMA, VMD, PAT/memtype, and generic PCI types. Integration role: architecture-specific metadata attached to root buses and used by scan/routing/resource code. Risk: many helpers compile away under config guards, so users must handle absent domain/MSI/NUMA features cleanly.
