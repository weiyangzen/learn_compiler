# Research: sources/bpf-next/arch/mips/include/asm/ip32/mace.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/ip32/mace.h`
- Purpose: detailed SGI MACE multimedia/communications engine register layout.
- Important symbols/config: top-level `struct sgi_mace` and nested blocks for PCI, ethernet, audio, parallel DMA, ISA control, PS/2, I2C, timers, plus many interrupt/status/control bit definitions and memory windows.
- Dependencies/integration/risk: foundational for IP32 platform drivers. High-risk MMIO header because it encodes packed hardware layout with large padding regions; consumers must match access width and endianness exactly.
