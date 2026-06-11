# Research: sources/bpf-next/arch/parisc/kernel/pci.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/pci.c`
- Purpose: PA-RISC PCI BIOS/port-space glue, including host-bus-adapter registration, I/O port dispatch, bridge setup, resource alignment, and device enable policy.
- Important symbols/configuration: global ops pointers `pci_port` and `pci_bios`; port trampolines `inb/inw/inl` and `outb/outw/outl`; init/fixup helpers `pcibios_init`, `pcibios_fixup_bus`, `pcibios_set_master`, `pcibios_init_bridge`, `pcibios_align_resource`, `pcibios_enable_device`, `pcibios_register_hba`. `CONFIG_EISA` reserves bus 0 semantics for EISA access.
- Dependencies: generic PCI core, EISA helpers, PA-RISC I/O conventions (`PCI_PORT_HBA`, `PCI_PORT_ADDR`), and host bridge specific ops provided elsewhere.
- Integration role: bridges Linux generic PCI code to PA-RISC firmware and bus-controller implementations. The port I/O wrappers are the user-visible compatibility layer for legacy drivers.
- Risks: `PCI_HBA_MAX` is fixed at 32; port-space correctness depends on proper HBA registration and address encoding; some behavior is delegated through nullable firmware ops and emits only warnings if missing.
- Study notes: the most PA-RISC-specific aspect is multiplexing EISA and PCI port space through the same API, with bus 0 reserved for EISA. Resource alignment is conservative and driven by `PCIBIOS_MIN_IO/MEM`.
