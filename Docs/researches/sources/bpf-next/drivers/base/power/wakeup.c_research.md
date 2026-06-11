# Research: sources/bpf-next/drivers/base/power/wakeup.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/power/wakeup.c`
- Purpose: system-wide wakeup-event framework: wakeup source lifecycle, event accounting, suspend-abort logic, IRQ wake tracking, debugfs stats, and BPF kfunc exposure.
- Important symbols: global counters `combined_event_count`, `saved_count`, `pm_abort_suspend`; wakeup source lifecycle `wakeup_source_register()/unregister()`, internal create/add/remove/destroy helpers; device attachment `device_wakeup_enable()/disable()`, `device_set_wakeup_capable()`, `device_set_wakeup_enable()`; event APIs `__pm_stay_awake()`, `__pm_relax()`, `pm_wakeup_ws_event()`, device wrappers; suspend coordination `pm_wakeup_pending()`, `pm_get_wakeup_count()`, `pm_save_wakeup_count()`, `pm_system_wakeup()`, `pm_system_irq_wakeup()`; debugfs seq ops for `wakeup_sources`; BPF kfuncs `bpf_wakeup_sources_read_lock/unlock/get_head`.
- Dependencies: SRCU for wakeup source list traversal, timers, debugfs, suspend core, trace/events, wake IRQ helpers, optional `CONFIG_PM_AUTOSLEEP` and `CONFIG_BPF_SYSCALL`.
- Integration role: central bookkeeping for “keep system awake / abort suspend” semantics used by drivers, PM core, sysfs stats, and suspend-to-idle wake handling.
- Risks: counter packing uses one atomic with high bits for completed events and low bits for in-progress, so readers must use helper split logic; timer- and caller-driven relax paths can race, handled via `active_count` vs `relax_count`; wakeup IRQ tracking stores only two IRQs.
- Study notes: `pm_wakeup_event()`-style flows are time-bounded, while `pm_stay_awake()/pm_relax()` are explicitly balanced; deleted wakeup-source stats are accumulated into synthetic `deleted_ws`; BPF API encodes SRCU index in an opaque pointer for verifier compatibility.
