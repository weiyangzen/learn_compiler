# Research: sources/bpf-next/arch/arc/include/asm/irqflags-arcv2.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/irqflags-arcv2.h`
ARCv2 interrupt flag manipulation and IRQ-control register definitions. It provides `arch_local_irq_save/restore/enable/disable/save_flags`, disabled-state queries, softirq trigger/clear helpers, and assembly macros for trace-aware IRQ enable/disable. Integration role is foundational for locking and entry code. Risk: saved flags are encoded specially to match `clri/seti`, so callers must treat them as opaque.
