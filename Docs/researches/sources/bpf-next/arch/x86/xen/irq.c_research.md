# Research: sources/bpf-next/arch/x86/xen/irq.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/irq.c`
- Purpose: Xen IRQ/paravirt interrupt flag bootstrap and halt/block behavior.
- Important symbols: `xen_force_evtchn_callback()`, `xen_safe_halt()`, `xen_halt()`, `xen_init_irq_ops()`.
- Behavior: forces event-channel callbacks by making a benign Xen hypercall; maps `safe_halt` to `SCHEDOP_block`; for disabled-IRQ halt, explicitly downs the VCPU instead of blocking with interrupts enabled.
- Dependencies/integration: installs early `pv_ops.irq` stubs and sets `x86_init.irqs.intr_init = xen_init_IRQ`.
- Risks: these are early/low-level semantics, so wrong usage would deadlock or mis-handle event delivery. `xen_safe_halt()` assumes the hypervisor call succeeds and `BUG()`s otherwise.
- Study notes: useful mainly as the bridge between generic paravirt IRQ abstractions and Xen event-channel wakeup rules.
