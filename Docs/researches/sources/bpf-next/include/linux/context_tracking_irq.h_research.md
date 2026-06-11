# Research: sources/bpf-next/include/linux/context_tracking_irq.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/context_tracking_irq.h`
Purpose: IRQ/NMI entry/exit helpers for context tracking, with compile-time stubs when idle context tracking is off.

- Important symbols: `ct_irq_enter`, `ct_irq_exit`, `ct_irq_enter_irqson`, `ct_irq_exit_irqson`, `ct_nmi_enter`, `ct_nmi_exit`.
- Configuration: only real declarations under `CONFIG_CONTEXT_TRACKING_IDLE`.
- Dependencies: none beyond common compiler macros.
- Integration role: used from low-level interrupt/NMI entry code to keep context-tracking nesting coherent.
- Risks: build-time stubs erase behavior entirely in non-idle-tracking configs, so call sites must not depend on side effects.
- Study notes: intentionally narrow façade over implementation elsewhere.
