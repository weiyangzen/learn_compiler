# Research: sources/bpf-next/arch/mips/bcm63xx/irq.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/irq.c`
Purpose: full BCM63xx interrupt-controller implementation for internal and external IRQs, including cascaded modes and SMP affinity support. Important symbols: generated `BUILD_IPIC_INTERNAL(32/64)` dispatch/mask/unmask helpers, `plat_irq_dispatch()`, `bcm63xx_external_irq_set_type()`, `arch_init_irq()`. Dependencies: CPU-specific PERF IRQ stat/mask/extirq config registers, MIPS CPU IRQ layer, optional SMP affinity logic. Integration: central interrupt topology setup for all BCM63xx machines. Risks/study notes: register layouts vary widely per SoC; cascaded external IRQ handling changes both CPU cause routing and masking semantics; this file is a key place to study if debugging lost interrupts.
