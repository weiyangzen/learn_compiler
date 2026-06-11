# Research: sources/bpf-next/kernel/irq/resend.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/resend.c`
- Purpose: interrupt replay/resend support when hardware retrigger is absent or insufficient, including software resend via tasklet and optional explicit interrupt injection.
- Important symbols: software resend list/tasklet under `CONFIG_HARDIRQS_SW_RESEND`; `check_irq_resend()` main decision point; `try_retrigger()` hardware/hierarchy retrigger; `irq_inject_interrupt()` debug/test interface.
- Configuration pivots: `CONFIG_HARDIRQS_SW_RESEND` enables tasklet-based resend and nested-thread parent fallback; `CONFIG_IRQ_DOMAIN_HIERARCHY` enables hierarchy retrigger fallback; `CONFIG_GENERIC_IRQ_INJECTION` exports injection helper.
- Dependencies: irq descriptor state bits (`IRQS_PENDING`, `IRQS_REPLAY`), chip `irq_retrigger`, hierarchy retrigger helper, tasklets, and irqchip-state injection.
- Integration role: recovery path for pending/replayed interrupts used by core flow handlers and debug facilities.
- Risks: level-triggered IRQs are intentionally excluded; nested-thread resend only works if `parent_irq` is set; software resend rejects handlers that must run strictly in IRQ context; replay state must be kept consistent to avoid duplicate injection.
- Study notes: distinguish “hardware retrigger”, “software resend”, and “explicit injection”; `check_irq_resend()` arbitrates among them.
