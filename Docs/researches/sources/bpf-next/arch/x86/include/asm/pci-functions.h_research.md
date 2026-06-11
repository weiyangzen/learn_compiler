# Research: sources/bpf-next/arch/x86/include/asm/pci-functions.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pci-functions.h`
Provides numeric PCI BIOS function IDs like `PCIBIOS_READ_CONFIG_DWORD` and `PCIBIOS_FIND_PCI_DEVICE`. Integration role: constants for legacy BIOS-mediated PCI calls. Risk: legacy-only namespace, mostly relevant to compat/firmware paths rather than modern MMCONFIG.
