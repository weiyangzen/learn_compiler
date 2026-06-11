# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7770.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7770.c`
SH7770 bring-up publishes ten SCIF ports and three TMU blocks, then defines a large interrupt topology covering timers, audio, graphics, DMA, SCIF groups, and external IRQ/IRL mode selection. Important symbols are the grouped interrupt abstractions (`TMU`, `DMAC`, `I2S`, `SRC`, `GFX3D`, `SPI`, `SCIF`, `BBDMAC`) and `plat_irq_setup_pins()` which switches between IRQ and IRL handling through `INTC_ICR0` and mask registers. Dependencies are mainly the SH INTC core and early-platform registration hooks. Risks: many SCIFs are coalesced into grouped interrupt IDs, which simplifies tables but can hide sub-source detail.
