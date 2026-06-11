# Research: sources/bpf-next/arch/microblaze/kernel/irq.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/irq.c`
Minimal interrupt wrapper: `do_IRQ()` brackets `handle_arch_irq()` with tracing, `irq_enter()/irq_exit()`, and `set_irq_regs()`, while `init_IRQ()` bootstraps the irqchip tree. Integration is with `_interrupt` in `entry.S` and generic IRQ core; risk is low and mostly in external irqchip configuration.
