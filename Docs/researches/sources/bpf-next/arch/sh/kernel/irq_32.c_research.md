# Research: sources/bpf-next/arch/sh/kernel/irq_32.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/irq_32.c`
- Purpose: SHcompact IRQ flag primitives; `arch_local_irq_restore()` reconstructs SR interrupt-mask state, and `arch_local_save_flags()` captures just the mask bits.
- Integration: exported arch IRQ helpers used widely by locking and low-level code. Risk/study: only IRQ-disable bits are preserved/restored, not a full SR snapshot.
