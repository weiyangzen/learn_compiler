# Research: sources/bpf-next/kernel/irq/manage.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/manage.c`
- Purpose: main IRQ management API implementation: request/free IRQs, threaded IRQ handling, affinity control, enable/disable, wakeup, NMI/per-CPU variants, and irqchip state access.
- Important symbols: synchronization helpers `synchronize_hardirq()` / `synchronize_irq()`; affinity stack `irq_do_set_affinity()`, `irq_set_affinity_locked()`, notifier plumbing; request/free core `__setup_irq()` / `__free_irq()`; thread machinery `irq_thread()`, `irq_wake_thread()`, forced-threading helpers; public allocation APIs `request_threaded_irq()`, `request_any_context_irq()`, `request_nmi()`, `request_percpu_irq_affinity()`.
- Configuration pivots: `CONFIG_SMP` gates affinity/default affinity/proc-visible masks; `CONFIG_IRQ_FORCED_THREADING` enables boot-time `threadirqs`; `CONFIG_PREEMPT_RT` changes irq_work and forced-thread behavior; `CONFIG_HARDIRQS_SW_RESEND` enables parent-IRQ linkage; `CONFIG_IRQ_DOMAIN_HIERARCHY` matters for deactivated-affinity and NMI eligibility.
- Dependencies: heavily depends on `internals.h` helpers/macros, irq descriptor locking (`desc->lock`, `request_mutex`, chip bus locks), irq-domain activation APIs, kernel threads/workqueues, cpumasks, and PM hooks (`irq_pm_install_action()` / `_remove_action()`).
- Integration role: this is the driver-facing control plane of genirq. Request/free/enable/disable APIs funnel through here, while low-level irqchip/domain implementations are invoked through callbacks.
- Risks: very lock-order sensitive (`request_mutex` -> bus lock -> `desc->lock`); request/free races are managed carefully but easy to break; forced threading rewrites handlers/secondary actions; shared IRQ compatibility rules are strict and spread across trigger/oneshot/percpu/NMI checks; activation and deactivation paths differ for hierarchy-managed interrupts.
- Study notes: follow one full lifecycle: `request_threaded_irq()` -> `__setup_irq()` -> optional `irq_activate()`/thread creation -> interrupt handling/thread wake -> `free_irq()` -> `__free_irq()` -> `__synchronize_irq()` -> `irq_domain_deactivate_irq()`.
