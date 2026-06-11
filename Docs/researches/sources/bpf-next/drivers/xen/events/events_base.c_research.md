# Research: sources/bpf-next/drivers/xen/events/events_base.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/events/events_base.c`
Purpose: core Xen event-channel to Linux IRQ bridge. It owns dynamic `irq <-> evtchn` mapping, IRQ type bookkeeping (`IRQT_PIRQ/VIRQ/IPI/EVTCHN`), chip registration, CPU affinity, suspend/resume rebinding, and late-EOI handling.

Important symbols/configuration:
- `struct irq_info` is the central per-IRQ object: type, evtchn, bound CPU, refcounting, PIRQ metadata, late-EOI state, masking reasons, and xenbus linkage.
- `evtchn_to_irq`, `virq_to_irq`, `ipi_to_irq`, `ipi_to_evtchn`, `legacy_info_ptrs` implement the various lookup paths.
- Module params `xen.event_loop_timeout`, `xen.event_eoi_delay`, and `xen.fifo_events` tune event loop timeout, deferred EOI delay, and FIFO-vs-2level ABI selection.
- IRQ chips `xen_dynamic_chip`, `xen_lateeoi_chip`, `xen_pirq_chip`, `xen_percpu_chip` encode Linux IRQ semantics for different Xen event types.

Dependencies:
- Heavy reliance on Xen hypercalls (`EVTCHNOP_*`, `PHYSDEVOP_*`, `HVMOP_*`, `VCPUOP_send_nmi`) and Xenbus device accounting.
- Calls ABI-specific hooks from `events_internal.h` via `evtchn_ops`; actual event transport comes from `events_fifo.c` or the 2-level backend.
- Tied into Linux IRQ core, CPU hotplug, RCU workqueues, and per-CPU state.

Integration role:
- Exported API surface for most Xen interrupt consumers: `bind_evtchn_*`, `bind_virq_*`, `bind_ipi_*`, `notify_remote_via_irq`, `xen_irq_lateeoi`, `xen_evtchn_do_upcall`, `xen_irq_resume`, `xen_set_irq_priority`, `evtchn_get/put`.
- `xen_init_IRQ()` selects the event-channel ABI, masks all ports initially, sets callback vectors/PCI IRQ bootstrap on x86, and initializes EOI bookkeeping.

Risks:
- Concurrency is delicate: lock hierarchy is explicit, but code mixes mutexes, descriptor locks, per-CPU locks, raw spinlocks, and RCU.
- Late-EOI logic depends on `is_active`, `irq_epoch`, delayed work ordering, and affinity changes; regressions here can cause dropped or repeated interrupts.
- Resume/rebind paths assume mappings are rebuilt in a precise order.
- PIRQ behavior depends on hypervisor semantics (`PIRQ_NEEDS_EOI`, shareability, MSI group rules), so backend/version differences matter.

Study notes:
- Follow lifecycle paths: `xen_irq_init()` -> `xen_irq_info_*_setup()` -> chip handler callbacks -> `__unbind_from_irq()` / `xen_free_irq()`.
- For interrupt delivery, read `handle_irq_for_port()` and `xen_evtchn_do_upcall()` together with the ABI backend’s `handle_events`.
- For deferred completion behavior, trace `lateeoi_ack_dynirq()` / `xen_irq_lateeoi_locked()` / `xen_irq_lateeoi_worker()`.
