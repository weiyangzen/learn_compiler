# Research: sources/bpf-next/arch/m68k/include/asm/amigayle.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/amigayle.h`
- Register definitions for the Gayle chip used on Amiga 1200-class machines, including memory-map regions for PCMCIA/IDE and the `struct GAYLE` register block.
- Integration role is low-level IDE and PCMCIA support on Gayle-based hardware. Risk/study note: the header itself warns the reverse-engineered definitions may be incomplete; it also depends on `zTwoBase` and related Amiga MMIO conventions from `amigahw.h`.
