# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/pci.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/pci.h`
Purpose: Loongson2EF PCI host constants. It exports `loongson_pci_ops`, IO start offset, and either address-window-based or PCIMAP-based PCI memory aperture definitions, integrating the platform PCI host bridge with generic PCI code. Risks/study: behavior diverges sharply depending on `CONFIG_CPU_SUPPORTS_ADDRWINCFG`.
