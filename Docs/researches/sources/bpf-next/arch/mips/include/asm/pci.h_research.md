# Research: sources/bpf-next/arch/mips/include/asm/pci.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/pci.h`
Purpose: MIPS PCI architecture interface between board code and common PCI code. Important symbols: `struct pci_controller`, `register_pci_controller()`, `pcibios_map_irq`, `pcibios_plat_dev_init`, `pci_load_of_ranges`, domain helpers (`pci_proc_domain`, `set_pci_need_domain_info`), and minimum IO/MEM constants.

Dependencies/integration: ties device tree, IO resources, PCI ops, and domain numbering into the common PCI subsystem; conditionalized heavily by `CONFIG_PCI_DRIVERS_LEGACY`, `CONFIG_OF`, and domain configs. Risks/study notes: board code is expected to populate controller resources and bus-number methods correctly, and domain behavior differs depending on legacy vs generic PCI domain support.
