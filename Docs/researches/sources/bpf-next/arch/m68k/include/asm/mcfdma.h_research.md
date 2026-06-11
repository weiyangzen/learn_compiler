# Research: sources/bpf-next/arch/m68k/include/asm/mcfdma.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcfdma.h`
Purpose: register offsets and bitfields for ColdFire on-chip DMA engines. Key symbols: `MCFDMA_*` register offsets plus separate layouts for `!CONFIG_M5272` and `CONFIG_M5272`. Integration/risk/study: driver code uses this as pure hardware description; the two DMA variants are materially different, so wrong config selection would misprogram registers.
