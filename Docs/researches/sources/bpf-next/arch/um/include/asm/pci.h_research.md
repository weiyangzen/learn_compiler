# Research: sources/bpf-next/arch/um/include/asm/pci.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/pci.h`
- Purpose: UML PCI arch wrapper.
- Important symbols: generic PCI include and `pci_root_bus_fwnode()` override when `CONFIG_PCI_MSI`.
- Dependencies/integration: hooks MSI domain discovery into UML’s virtual PCI host bridge.
- Risks/study notes: comment calls the fwnode hook “an annoying hack”; it assumes the UML virt-pci stack is the only PCI root.
