# Research: sources/bpf-next/arch/arc/kernel/irq.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/irq.c`
`init_IRQ()` performs late interrupt-tree initialization with `irqchip_init()` and then invokes SMP and machine per-CPU init hooks for the boot CPU. `arch_do_IRQ()` is the common C IRQ entry: it wraps `generic_handle_domain_irq()` with `irq_enter()/irq_exit()` and `set_irq_regs()`. Integration role is small but central: low-level asm vectors hand off here. Risk is low in size but high in consequence if irqregs nesting or domain mapping is wrong.
