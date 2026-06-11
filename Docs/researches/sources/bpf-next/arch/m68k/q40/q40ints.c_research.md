# Research: sources/bpf-next/arch/m68k/q40/q40ints.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/q40/q40ints.c`
Purpose: Q40 interrupt controller, ISA interrupt demux, frame timer, and simple sound generation. Key symbols are `q40_init_IRQ`, `q40_irq_handler`, `q40_irq_enable/disable`, `q40_sched_init`, `q40_timer_int`, and `q40_mksound`; dependencies include `master_inb/outb`, autovector setup, and `do_IRQ()`. Risks are acknowledged in comments: IRQ source aliasing, reentrancy around handlers that re-enable interrupts, and partial masking of shared external IRQs; study the `disabled/mext_disabled/q40_state` logic carefully.
