# Research: sources/bpf-next/drivers/tty/hvc/hvc_irq.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvc_irq.c`
- Purpose: shared IRQ-based notifier glue for HVC backends.
- Important symbols/configuration: `hvc_handle_interrupt()`, `notifier_add_irq()`, `notifier_del_irq()`, `notifier_hangup_irq()`.
- Dependencies: backend passes IRQ number in `hvc_alloc(..., data, ...)`; generic code calls `hvc_poll()` and `hvc_kick()` from interrupt context.
- Integration role: provides the default `hv_ops` notifier callbacks used by multiple backends (`opal` raw mode, `vio` raw mode, Xen, etc.).
- Risks and study notes: handler always returns `IRQ_HANDLED`; correctness depends on shared-thread polling rather than per-device interrupt work; `hp->flags` flows directly into `request_irq()`.
