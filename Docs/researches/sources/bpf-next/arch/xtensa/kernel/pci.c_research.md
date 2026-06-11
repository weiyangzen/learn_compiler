# Research: sources/bpf-next/arch/xtensa/kernel/pci.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/pci.c`
Purpose: basic PCI host support helpers. Key symbols: `pcibios_align_resource`, `pcibios_fixup_bus`, `pci_iobar_pfn`. Dependencies: PCI controller bridge data in `sysdata`. Integration role: resource allocation, subordinate-bus setup, and `/proc/bus/pci` mmap translation. Risks/study notes: I/O alignment logic intentionally avoids ISA alias ranges; wrong `sysdata` breaks mmap PFN conversion.
