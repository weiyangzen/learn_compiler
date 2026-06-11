# Research: sources/bpf-next/arch/m68k/include/asm/mcfintc.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcfintc.h`
Purpose: constants and helpers for the simple ColdFire interrupt controller. Key symbols: `MCFSIM_ICR_*`, `MCFINTC_*` IMR bit positions, `mcf_irq2imr[]`, `mcf_mapirq2imr()`, `mcf_setimr()/clrimr()`. Integration/risk/study: board/CPU init code must build the IRQ-to-IMR mapping because IRQ numbers do not map 1:1 to mask bits.
