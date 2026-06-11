## `sources/bpf-next/kernel/irq/irqdomain.c`
- Purpose: core IRQ-domain implementation for mapping firmware/hardware interrupt identifiers (`fwnode`, OF/ACPI/software nodes, `hwirq`) into Linux virtual IRQs, including both legacy flat domains and hierarchical domains.
- Important symbols: global registry/state (`irq_domain_list`, `irq_domain_mutex`, `irq_default_domain`); fwnode wrapper type `struct irqchip_fwid`; creation path `__irq_domain_create()` / `__irq_domain_instantiate()`; mapping lifecycle `irq_domain_associate*()`, `irq_create_mapping_affinity()`, `irq_create_fwspec_mapping()`, `irq_dispose_mapping()`, `__irq_resolve_mapping()`.
- Configuration pivots: `CONFIG_IRQ_DOMAIN_HIERARCHY` enables parent/child `irq_data` chains, recursive alloc/free/activate/deactivate, push/pop APIs, and hierarchy trimming; `CONFIG_IRQ_DOMAIN_NOMAP` enables direct/no-revmap domains; `CONFIG_GENERIC_IRQ_DEBUGFS` exposes debugfs domain dumps; `CONFIG_SPARSE_IRQ` conditionally instantiates descriptors.
- Dependencies: uses irq descriptors/data/chips, firmware node APIs, OF/ACPI helpers, radix tree + RCU revmap storage, MSI helpers (`msi_device_domain_alloc_wired()` / `_free_wired()`), debugfs, and domain callbacks in `struct irq_domain_ops`.
- Integration role: this is the boundary between firmware descriptions and the generic IRQ core. Driver/domain-specific code plugs in via `ops->{match,select,translate,xlate,map,unmap,alloc,free,activate,deactivate}` while the file centralizes descriptor allocation, reverse mapping, and default-domain behavior.
- Risks: lifetime/ownership is subtle around domain names and allocated fwnodes; mapping updates require `domain->root->mutex` and mixed RCU/radix usage; hierarchy push/pop mutates embedded `irq_data` in place and depends on no active action; mismatch between trigger types during `irq_create_fwspec_mapping()` is handled but easy for providers to get wrong.
- Study notes: read in three layers: domain naming/registration, non-hierarchical map/unmap flow, then hierarchical allocation flow (`irq_domain_alloc_irqs_locked()` through `irq_domain_insert_irq()` and activation/deactivation).

## `sources/bpf-next/kernel/irq/kexec.c`
- Purpose: masks/shuts down started interrupts during kexec transition so the new kernel does not inherit active or forwarded interrupt state.
- Important symbols: single exported routine `machine_kexec_mask_interrupts()`; per-descriptor loop via `for_each_irq_desc`; optional active-state clearing with `irq_set_irqchip_state(..., IRQCHIP_STATE_ACTIVE, false)`.
- Configuration pivot: `CONFIG_GENERIC_IRQ_KEXEC_CLEAR_VM_FORWARD` adds logic to clear “forwarded to VM” active state before falling back to EOI.
- Dependencies: irq descriptors, irq chips, `irqd_is_started()`, `irqd_irq_inprogress()`, chip `irq_eoi`, and `irq_shutdown()`.
- Integration role: late shutdown/switch-over support for architectures using generic IRQ infrastructure during kexec.
- Risks: relies on chip callbacks being safe in this late context; only started IRQs are processed; forwarded-interrupt cleanup is best-effort and falls back to EOI semantics.
- Study notes: this is a narrow teardown hook; compare with normal suspend/shutdown paths in `pm.c` and `manage.c` to understand differences.

## `sources/bpf-next/kernel/irq/manage.c`
- Purpose: main IRQ management API implementation: request/free IRQs, threaded IRQ handling, affinity control, enable/disable, wakeup, NMI/per-CPU variants, and irqchip state access.
- Important symbols: synchronization helpers `synchronize_hardirq()` / `synchronize_irq()`; affinity stack `irq_do_set_affinity()`, `irq_set_affinity_locked()`, notifier plumbing; request/free core `__setup_irq()` / `__free_irq()`; thread machinery `irq_thread()`, `irq_wake_thread()`, forced-threading helpers; public allocation APIs `request_threaded_irq()`, `request_any_context_irq()`, `request_nmi()`, `request_percpu_irq_affinity()`.
- Configuration pivots: `CONFIG_SMP` gates affinity/default affinity/proc-visible masks; `CONFIG_IRQ_FORCED_THREADING` enables boot-time `threadirqs`; `CONFIG_PREEMPT_RT` changes irq_work and forced-thread behavior; `CONFIG_HARDIRQS_SW_RESEND` enables parent-IRQ linkage; `CONFIG_IRQ_DOMAIN_HIERARCHY` matters for deactivated-affinity and NMI eligibility.
- Dependencies: heavily depends on `internals.h` helpers/macros, irq descriptor locking (`desc->lock`, `request_mutex`, chip bus locks), irq-domain activation APIs, kernel threads/workqueues, cpumasks, and PM hooks (`irq_pm_install_action()` / `_remove_action()`).
- Integration role: this is the driver-facing control plane of genirq. Request/free/enable/disable APIs funnel through here, while low-level irqchip/domain implementations are invoked through callbacks.
- Risks: very lock-order sensitive (`request_mutex` -> bus lock -> `desc->lock`); request/free races are managed carefully but easy to break; forced threading rewrites handlers/secondary actions; shared IRQ compatibility rules are strict and spread across trigger/oneshot/percpu/NMI checks; activation and deactivation paths differ for hierarchy-managed interrupts.
- Study notes: follow one full lifecycle: `request_threaded_irq()` -> `__setup_irq()` -> optional `irq_activate()`/thread creation -> interrupt handling/thread wake -> `free_irq()` -> `__free_irq()` -> `__synchronize_irq()` -> `irq_domain_deactivate_irq()`.

## `sources/bpf-next/kernel/irq/matrix.c`
- Purpose: CPU-local/global bitmap allocator for interrupt/vector slots, especially for architectures/controllers that need per-CPU vector accounting.
- Important symbols: `struct cpumap` and `struct irq_matrix`; allocation helpers `matrix_alloc_area()`, `matrix_find_best_cpu()`, `matrix_find_best_cpu_managed()`; public API `irq_matrix_alloc*()`, `irq_matrix_free()`, `irq_matrix_reserve*()`, `irq_matrix_online/offline()`.
- Configuration pivot: `CONFIG_GENERIC_IRQ_DEBUGFS` adds snapshot dumping via `irq_matrix_debug_show()`.
- Dependencies: percpu allocation, bitmap helpers, cpumasks, CPU online iteration, and tracepoints from `trace/events/irq_matrix.h`.
- Integration role: provides reusable accounting/allocation substrate for vector-managed IRQ backends; distinguishes regular, managed, and system-reserved slots.
- Risks: accounting is subtle across online/offline CPUs, managed vs non-managed allocations, and reserved-vs-real allocations; `irq_matrix_free()` only decrements `total_allocated` when CPU is online, which is deliberate but worth checking against caller expectations.
- Study notes: understand the three maps first: per-CPU `alloc_map`, per-CPU `managed_map`, and global `system_map`; then track how `available`, `managed_allocated`, `global_available`, and `global_reserved` move.

## `sources/bpf-next/kernel/irq/migration.c`
- Purpose: helpers for completing or cleaning up pending IRQ affinity moves, especially around CPU hotplug and masked-interrupt migration.
- Important symbols: `irq_fixup_move_pending()`, `irq_force_complete_move()`, `irq_move_masked_irq()`, `__irq_move_irq()`, `irq_can_move_in_process_context()`.
- Dependencies: irq descriptor/data/chip accessors, pending affinity masks on `irq_desc`, `irq_do_set_affinity()`, hierarchy parent traversal.
- Integration role: this is the bridge between affinity-setting logic in `manage.c` and actual deferred move completion in interrupt flow/hotplug contexts.
- Risks: assumes caller masking/locking discipline (`assert_raw_spin_locked(&desc->lock)` in `irq_move_masked_irq()`); `pending_mask` must remain consistent across hotplug; top-level `irq_data` normalization is relied on to avoid partial hierarchy moves.
- Study notes: pair this file with `irq_set_affinity_locked()` in `manage.c`; the “move pending” bit is the key shared state.

## `sources/bpf-next/kernel/irq/msi.c`
- Purpose: generic MSI infrastructure for device-scoped MSI domains, MSI descriptor storage, domain creation, IRQ allocation/free, sysfs exposure, and hierarchical MSI activation/affinity handling.
- Important symbols: per-device state `struct msi_device_data`; descriptor allocation/store helpers `msi_alloc_desc()`, `msi_insert_desc()`, `msi_domain_first_desc()` / `msi_next_desc()`; domain creation `msi_create_irq_domain()`, `msi_create_parent_irq_domain()`, `msi_create_device_irq_domain()`; generic domain ops `msi_domain_alloc/free/activate/deactivate/translate`; allocation frontends `msi_domain_alloc_irqs_*()`, `msi_domain_alloc_irq_at()`, wired-MSI helpers.
- Configuration pivots: `CONFIG_SYSFS` creates `msi_irqs` files; `CONFIG_PCI_MSI_ARCH_FALLBACKS` / `CONFIG_PCI_XEN` enable bulk sysfs population helpers; behavior also varies by bus token and MSI flags in `struct msi_domain_info`.
- Dependencies: irqdomain hierarchy, generic IRQ activation, device core/devres, xarray-backed descriptor stores, PCI MSI attributes, sysfs, cpumasks, and domain-specific `msi_domain_ops` / `msi_parent_ops`.
- Integration role: central abstraction layer between device-specific MSI descriptor management and irqdomain-based interrupt provisioning. It lets parent MSI domains constrain child device domains while keeping per-device bookkeeping in one place.
- Risks: ownership/lifetime is intricate: descriptors, per-device domains, allocated named fwnodes, and copied `msi_domain_template` bundles all move together; `msi_check_reservation_mode()` and early activation are easy to misuse; PCI multi-MSI special cases affect allocation/failure semantics; visible code issue: `msi_domain_free_irqs_range()` is followed by `EXPORT_SYMBOL_GPL(msi_domain_free_irqs_all)`, which looks like an export-name mismatch in this snippet.
- Study notes: split study into four parts: descriptor store/xarray mechanics, domain creation, virq allocation path (`__msi_domain_alloc_irqs()`), and free path (`__msi_domain_free_irqs()` plus descriptor cleanup).

## `sources/bpf-next/kernel/irq/pm.c`
- Purpose: IRQ-specific suspend/resume handling, including wakeup-armed interrupts, early resume, and per-action suspend semantics.
- Important symbols: `irq_pm_handle_wakeup()`, accounting hooks `irq_pm_install_action()` / `_remove_action()`, suspend/resume core `suspend_device_irqs()`, `resume_device_irqs()`, `rearm_wake_irq()`.
- Dependencies: irq descriptor state bits (`IRQS_SUSPENDED`, `IRQS_PENDING`), wakeup flags on `irq_data`, chip flags such as `IRQCHIP_ENABLE_WAKEUP_ON_SUSPEND` and `IRQCHIP_MASK_ON_SUSPEND`, PM core wakeup notifier `pm_system_irq_wakeup()`, syscore registration.
- Integration role: ties genirq state into system suspend/resume ordering and per-handler flags like `IRQF_NO_SUSPEND`, `IRQF_COND_SUSPEND`, `IRQF_FORCE_RESUME`, `IRQF_EARLY_RESUME`.
- Risks: depth manipulation during suspend/resume is nontrivial; wakeup-enabled disabled IRQs may be temporarily enabled on suspend; correctness depends on action-depth counters staying consistent with request/free paths in `manage.c`.
- Study notes: follow `suspend_device_irq()` and `resume_irq()` together; most semantics come from combining descriptor state bits with action counters.

## `sources/bpf-next/kernel/irq/proc.c`
- Purpose: `/proc/irq/*` management and `/proc/interrupts` rendering.
- Important symbols: proc registration lifecycle `register_irq_proc()`, `unregister_irq_proc()`, `register_handler_proc()`, `unregister_handler_proc()`; affinity readers/writers; `show_interrupts()` main `/proc/interrupts` formatter.
- Configuration pivots: `CONFIG_SMP` enables affinity, hint, effective affinity, and node files; `CONFIG_GENERIC_IRQ_EFFECTIVE_AFF_MASK` adds effective-affinity views; `CONFIG_GENERIC_IRQ_SHOW` enables `show_interrupts()`.
- Dependencies: procfs helpers, seq_file, cpumask parsing/printing, irq descriptor locking, `irq_default_affinity`, per-CPU interrupt stats, and hidden/chained descriptor filters.
- Integration role: user-visible observability and limited control plane for IRQ affinity and interrupt statistics.
- Risks: relies on procfs lifetime guarantees plus separate sparse-IRQ/RCU rules for `/proc/interrupts`; user writes can only target affinity-capable IRQs and reject empty/offline masks; handler subdirectory names must be unique per IRQ.
- Study notes: the access-rules comment at the top is important; it explains why normal proc file handlers can dereference `irq_to_desc()` differently from `/proc/interrupts`.

## `sources/bpf-next/kernel/irq/resend.c`
- Purpose: interrupt replay/resend support when hardware retrigger is absent or insufficient, including software resend via tasklet and optional explicit interrupt injection.
- Important symbols: software resend list/tasklet under `CONFIG_HARDIRQS_SW_RESEND`; `check_irq_resend()` main decision point; `try_retrigger()` hardware/hierarchy retrigger; `irq_inject_interrupt()` debug/test interface.
- Configuration pivots: `CONFIG_HARDIRQS_SW_RESEND` enables tasklet-based resend and nested-thread parent fallback; `CONFIG_IRQ_DOMAIN_HIERARCHY` enables hierarchy retrigger fallback; `CONFIG_GENERIC_IRQ_INJECTION` exports injection helper.
- Dependencies: irq descriptor state bits (`IRQS_PENDING`, `IRQS_REPLAY`), chip `irq_retrigger`, hierarchy retrigger helper, tasklets, and irqchip-state injection.
- Integration role: recovery path for pending/replayed interrupts used by core flow handlers and debug facilities.
- Risks: level-triggered IRQs are intentionally excluded; nested-thread resend only works if `parent_irq` is set; software resend rejects handlers that must run strictly in IRQ context; replay state must be kept consistent to avoid duplicate injection.
- Study notes: distinguish “hardware retrigger”, “software resend”, and “explicit injection”; `check_irq_resend()` arbitrates among them.

## `sources/bpf-next/kernel/irq/settings.h`
- Purpose: internal accessor layer over `irq_desc->status_use_accessors`, preventing direct use of legacy IRQ setting macros and centralizing bit operations.
- Important symbols: remapped internal enum constants (`_IRQ_*`), poison macros redefining public names to `GOT_YOU_MORON`, and inline predicates/setters such as `irq_settings_can_request()`, `irq_settings_is_level()`, `irq_settings_set_trigger_mask()`, `irq_settings_is_hidden()`.
- Dependencies: `irq_desc`, trigger-type bit definitions, and callers throughout genirq.
- Integration role: low-level consistency layer used across the IRQ core to keep descriptor state manipulation centralized and grep-able.
- Risks: no locking in these accessors; callers must provide synchronization. The poison macros are intentionally hostile and will break code that uses old names directly.
- Study notes: this header is small but high leverage; many state transitions in other files are just wrappers around these helpers.

## `sources/bpf-next/kernel/irq/spurious.c`
- Purpose: detection, reporting, mitigation, and optional polling/fixup of spurious or misrouted interrupts.
- Important symbols: polling timer `poll_spurious_irq_timer`; recovery helpers `try_one_irq()`, `misrouted_irq()`, `poll_spurious_irqs()`; reporting `report_bad_irq()` / `__report_bad_irq()`; main accounting logic `note_interrupt()`.
- Configuration/runtime pivots: boot/module params `noirqdebug`, `irqfixup`, `irqpoll`; PREEMPT_RT explicitly rejects `irqfixup`/`irqpoll` boot options.
- Dependencies: irq descriptor state and counters (`irq_count`, `irqs_unhandled`, `threads_handled_last`), action flags (`IRQF_SHARED`, `IRQF_IRQPOLL`, timer flag), timers, jiffies, and interrupt event dispatch.
- Integration role: post-handler accounting path that decides whether an IRQ line is behaving badly and whether to disable/poll it.
- Risks: spurious detection for threaded shared IRQs is intentionally deferred and stateful (`SPURIOUS_DEFERRED` in the high bit); automatic disabling after 99,900/100,000 unhandled interrupts is aggressive by design; polling touches shared IRQ handlers outside normal dispatch cadence.
- Study notes: `note_interrupt()` is the key function. Read it with the comments; it explains why hardirq and threaded results are combined indirectly.

## `sources/bpf-next/kernel/irq_work.c`
- Purpose: per-CPU deferred callback framework runnable from hardirq/NMI-safe enqueue paths, with immediate or lazy execution depending on flags and kernel mode.
- Important symbols: per-CPU queues `raised_list`, `lazy_list`, `irq_workd`; claim/enqueue path `irq_work_claim()`, `irq_work_queue()`, `irq_work_queue_on()`; execution path `irq_work_single()`, `irq_work_run_list()`, `irq_work_run()`, `irq_work_tick()`; synchronization `irq_work_sync()`.
- Configuration pivots: `CONFIG_SMP` enables remote enqueue and wakeup irq_work; `CONFIG_PREEMPT_RT` routes non-hard irq_work to per-CPU threads (`irq_work/%u`) and changes wake/sync behavior.
- Dependencies: llist lockless lists, atomic flags in `work->node.a_flags`, scheduler/smpboot thread support, arch hook `arch_irq_work_raise()`, tracepoints, and rcuwait for completion.
- Integration role: generic low-latency deferred-execution substrate used by IRQ and scheduler-adjacent code paths that cannot always run work inline.
- Risks: semantics depend on flag bits (`IRQ_WORK_PENDING`, `IRQ_WORK_CLAIMED`, `IRQ_WORK_BUSY`, `IRQ_WORK_LAZY`, `IRQ_WORK_HARD_IRQ`); remote enqueue on SMP is not NMI-safe; PREEMPT_RT materially changes when callbacks run.
- Study notes: the main mental model is “claim once, enqueue on per-CPU llist, clear pending before callback, clear busy after callback”; the RT split between hard and lazy/threaded work is the main variant.
