# Research: sources/bpf-next/arch/x86/include/asm/pci-direct.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pci-direct.h`
Declares early direct PCI config-space I/O helpers (`read_pci_config*`, `write_pci_config*`) plus `early_pci_allowed()`. Integration role: pre-PCI-subsystem access path during early boot and quirks. Study note: this header is declaration-only; alignment, conf1/conf2/mmcfg policy lives elsewhere.
