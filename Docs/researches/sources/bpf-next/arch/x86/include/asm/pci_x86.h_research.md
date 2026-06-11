# Research: sources/bpf-next/arch/x86/include/asm/pci_x86.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pci_x86.h`
Main low-level PCI/x86 declaration header: probe flags, IRQ routing table structs, raw ops (`pci_raw_ops`), config locks, init entry points, MMCONFIG region definition, and AMD Fam10h-safe MMIO config accessors that force `%eax/%ax/%al`. Integration role: contracts among early PCI probing, BIOS/ACPI init, IRQ routing, and MMCONFIG mapping. Risk: packed routing structs are firmware ABI; the inline MMIO accessors are explicitly encoding silicon errata workarounds, so changing register constraints would be dangerous.
