# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_pci.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_pci.h`
Purpose: VSM-mediated PCI configuration ABI for CS5536 functions. It declares per-function config read/write helpers, interrupt numbers, virtual PCI IDs/class codes/BAR layouts, and expansion registers, integrating Linux PCI emulation/probing with chipset virtualization. Risks/study: many IDs are synthesized rather than hardware-discovered, so consistency with implementation is critical.
