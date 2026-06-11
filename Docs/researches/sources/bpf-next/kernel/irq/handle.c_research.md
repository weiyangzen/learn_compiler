# Research: sources/bpf-next/kernel/irq/handle.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/handle.c`
Core interrupt event dispatch: `__handle_irq_event_percpu()` iterates actions, traces entry/exit, optionally warns on long handler duration via boot param `irqhandler.duration_warn_us=`, wakes threaded handlers on `IRQ_WAKE_THREAD`, and enforces interrupts-disabled postconditions. `handle_irq_event()` wraps the dispatch with `IRQD_IRQ_INPROGRESS` state, randomness injection, and spurious/debug accounting; this file also provides `handle_bad_irq()`, `no_action()`, and generic arch-entry plumbing for `CONFIG_GENERIC_IRQ_MULTI_HANDLER`. Integration is at the center of hardirq execution; risk lies in handler contract enforcement and subtle thread/oneshot synchronization.
