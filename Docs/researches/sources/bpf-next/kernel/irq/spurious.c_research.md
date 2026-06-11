# Research: sources/bpf-next/kernel/irq/spurious.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/spurious.c`
- Purpose: detection, reporting, mitigation, and optional polling/fixup of spurious or misrouted interrupts.
- Important symbols: polling timer `poll_spurious_irq_timer`; recovery helpers `try_one_irq()`, `misrouted_irq()`, `poll_spurious_irqs()`; reporting `report_bad_irq()` / `__report_bad_irq()`; main accounting logic `note_interrupt()`.
- Configuration/runtime pivots: boot/module params `noirqdebug`, `irqfixup`, `irqpoll`; PREEMPT_RT explicitly rejects `irqfixup`/`irqpoll` boot options.
- Dependencies: irq descriptor state and counters (`irq_count`, `irqs_unhandled`, `threads_handled_last`), action flags (`IRQF_SHARED`, `IRQF_IRQPOLL`, timer flag), timers, jiffies, and interrupt event dispatch.
- Integration role: post-handler accounting path that decides whether an IRQ line is behaving badly and whether to disable/poll it.
- Risks: spurious detection for threaded shared IRQs is intentionally deferred and stateful (`SPURIOUS_DEFERRED` in the high bit); automatic disabling after 99,900/100,000 unhandled interrupts is aggressive by design; polling touches shared IRQ handlers outside normal dispatch cadence.
- Study notes: `note_interrupt()` is the key function. Read it with the comments; it explains why hardirq and threaded results are combined indirectly.
