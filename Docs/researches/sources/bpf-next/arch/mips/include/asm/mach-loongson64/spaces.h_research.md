# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/spaces.h`
Purpose: Loongson64 address-space overrides. It sets a 64-bit `CAC_BASE`, defines `PCI_PORT_BASE`, `PCI_IOBASE`, `PCI_IOSIZE`, `MAP_BASE`, and `IO_SPACE_LIMIT`, then includes generic spaces. Risks/study: the deliberate 128KB skip for NULL trapping is a notable ABI choice for port-space mapping.
