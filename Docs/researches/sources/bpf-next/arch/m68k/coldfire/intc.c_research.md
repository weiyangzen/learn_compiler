# Research: sources/bpf-next/arch/m68k/coldfire/intc.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/intc.c`
Support for the oldest ColdFire interrupt controller using one IMR and optional AVR autovector control. Key symbols are global `mcf_irq2imr[]`, `mcf_setimr()`/`mcf_clrimr()` width variants, `mcf_autovector()`, and `init_IRQ()` attaching a single level-trigger chip to all IRQs; it depends on per-platform population of `mcf_irq2imr` via `mcf_mapirq2imr()`. Integration is legacy IRQ masking for early parts; risks are sparse mapping semantics where IRQ 0 means “no IMR bit,” and no real trigger-type support.
