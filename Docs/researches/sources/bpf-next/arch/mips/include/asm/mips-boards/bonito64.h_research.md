# Research: sources/bpf-next/arch/mips/include/asm/mips-boards/bonito64.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-boards/bonito64.h`
Purpose: exhaustive Bonito64 system-controller register map and bitfield header. It exposes address windows, PCI config registers, GPIO/ICU/PCI-cache/DMA registers, and many encoding helpers around the `BONITO()` raw volatile accessor; dependencies include `_pcictrl_bonito`, `_pcictrl_bonito_pcicfg`, and basic integer types. Integration is board-controller bring-up and PCI/interrupt/memory-window programming; risks are extensive raw MMIO macro access, endian-sensitive semantics, and high bug surface from manual bitfield composition.
