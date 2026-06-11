# Research: sources/bpf-next/drivers/hv/mshv_eventfd.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_eventfd.c`
Purpose: eventfd-backed interrupt injection (`irqfd`) and guest MMIO write notification (`ioeventfd`) for `mshv`, modeled after KVM patterns.

Important symbols/configuration: `mshv_register_irq_ack_notifier()` / `mshv_notify_acked_gsi()` maintain per-partition RCU notifier lists. `mshv_try_assert_irq_fast()` uses shared VP register-page vector injection when Hyper-V/root-scheduler capabilities permit; otherwise `mshv_assert_irq_slow()` issues `hv_call_assert_virtual_interrupt()`. `mshv_irqfd_wakeup()` drains `eventfd`, refreshes routing via seqcount-protected cached LAPIC info, injects interrupts, and handles `EPOLLHUP` teardown. `ioeventfd` paths register Hyper-V doorbells with trigger size/value flags and signal eventfds from interrupt-context callbacks.

Dependencies/integration: depends on `mshv_root.h` partition/VP/routing helpers, Hyper-V interrupt control enums, SRCU/RCU synchronization, eventfd/poll/waitqueue APIs, and doorbell registration via `mshv_register_doorbell()` from SynIC/port code.

Risks: concurrency is dense: `pt_irqfds_lock`, `pt_irq_srcu`, RCU hlist membership, seqcount-protected routing snapshots, and async workqueue shutdown ordering all matter. There is a visible initialization hazard: the x86 resample-level-trigger check in `mshv_irqfd_assign()` examines `irqfd->irqfd_lapic_irq.lapic_control.level_triggered` before `mshv_irqfd_update()` populates it, so the validation may read zeroed state and wrongly reject/accept configurations. `mshv_eventfd_release()` calls `hlist_move_list(&pt->ioeventfds_list, &items)` on an uninitialized local `items`, which is unsafe unless some macro guarantees overwrite semantics; normally a destination head should be initialized first.

Study notes: the fast path is only for specific scheduler/capability combinations; study `mshv_root_main.c` VP dispatch logic together with the fast injection checks.
