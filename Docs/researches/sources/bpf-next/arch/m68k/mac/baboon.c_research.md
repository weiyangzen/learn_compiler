# Research: sources/bpf-next/arch/m68k/mac/baboon.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/baboon.c`
Handles the Baboon custom IC used on PowerBook 190 systems. `baboon_init()` detects the model and maps `BABOON_BASE`, `baboon_irq()` demultiplexes three interrupt bits from `mb_ifr`, `baboon_register_interrupts()` chains it on `IRQ_NUBUS_C`, and the enable/disable helpers proxy to the umbrella NuBus interrupt. Main risk is called out in comments: per-source masking/ack semantics are unclear, so support is intentionally minimal.
