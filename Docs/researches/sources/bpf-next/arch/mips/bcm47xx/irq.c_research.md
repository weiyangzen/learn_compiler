# Research: sources/bpf-next/arch/mips/bcm47xx/irq.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/irq.c`
Purpose: BCM47xx interrupt dispatch and bus-specific IRQ initialization. Important symbols: `plat_irq_dispatch()`, vectored helper generators, `arch_init_irq()`, BCMA timer IRQ rerouting to CPU IRQ7. Dependencies: MIPS CP0 cause/status, CPU IRQ init, BCMA register programming, earlier `bcm47xx_bus_setup()`. Integration: first post-`mm_init` arch callback, deliberately completes bus init before IRQ setup. Risks/study notes: IRQ ordering is explicit and hardware-specific; BCMA compare interrupt offsetting is non-obvious and essential for timer correctness.
