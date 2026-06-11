# Research: sources/bpf-next/arch/sparc/kernel/irq_64.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/irq_64.c`
Purpose: sparc64 IRQ subsystem covering sun4u IMAP/ICLR interrupts, sun4v sysino/cookie interrupts, mondo queue setup, and interrupt dispatch. Important symbols: `struct irq_handler_data`, `irq_init_hv()`, `sun4u_irq_*`, `sun4v_irq_*`, `sun4v_virq_*`, `build_irq()`, `sun4v_build_irq()`, `handler_irq()`, `sun4v_register_mondo_queues()`, `init_IRQ()`, `ivector_table`. Dependencies: hypervisor API negotiation, trap-block per-CPU state, device MMIO/hypervisor interrupt interfaces, softirq/hardirq stacks, SMP CPU mapping. Integration role: initializes the interrupt model for the current platform, allocates per-source handler state, and consumes IRQ worklists queued by the low-level vector trap path. Risks/study notes: two interrupt models coexist (sun4u physical IMAP/ICLR and sun4v HV APIs); cookie-only VIRQs materially change whether `ivector_table` is used at all.
