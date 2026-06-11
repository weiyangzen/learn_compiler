# Research: sources/bpf-next/arch/sparc/include/asm/pil.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pil.h`
Purpose: canonical interrupt priority level assignments for sparc64. It defines fixed PIL slots for SMP xcalls, deferred PCR work, KGDB, normal IRQ ceiling, and NMI. Integration is with trap table generation and low-level IRQ routing; risk is that these values are policy-critical and comments explain why `PIL_NMI` must remain above `local_irq_disable()` masking.
