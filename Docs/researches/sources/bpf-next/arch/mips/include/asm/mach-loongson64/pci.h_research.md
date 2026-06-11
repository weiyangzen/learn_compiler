# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/pci.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/pci.h`
Purpose: Loongson64 PCI host constants. It exports `loongson_pci_ops`, `LOONGSON_PCI_IO_START`, and a fixed PCI memory aperture `[0x40000000, 0x7effffff]`, integrating the host bridge with generic PCI code. Risks/study: simpler than the 2EF variant because it does not expose address-window alternatives here.
