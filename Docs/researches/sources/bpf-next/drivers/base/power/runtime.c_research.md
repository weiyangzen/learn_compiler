# Research: sources/bpf-next/drivers/base/power/runtime.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/power/runtime.c`
- Purpose: core runtime PM state machine for `struct device`, covering idle/suspend/resume transitions, autosuspend timing, parent/child accounting, supplier links, wake IRQ coordination, and devres helpers.
- Important symbols: callback resolution via `__rpm_get_callback()` / `RPM_GET_CALLBACK`; state/accounting via `update_pm_runtime_accounting()`, `__update_runtime_status()`, `pm_runtime_active_time()`, `pm_runtime_suspended_time()`; transition engines `rpm_idle()`, `rpm_suspend()`, `rpm_resume()`; public entry points `__pm_runtime_idle()`, `__pm_runtime_suspend()`, `__pm_runtime_resume()`, `__pm_runtime_set_status()`, `pm_runtime_barrier()`, `pm_runtime_enable()/disable()`, autosuspend helpers, forbid/allow, `pm_runtime_force_suspend()/resume()`.
- Dependencies: device PM core state in `dev->power`, workqueue `pm_wq`, hrtimers, wait queues, device links, PM QoS, wake IRQ helpers from `pm_wakeirq.h`, tracepoints in `trace/events/rpm.h`.
- Integration role: this is the central implementation behind exported runtime-PM APIs used by drivers and bus/class/type/domain PM ops; it also bridges runtime PM with parent hierarchy, supplier/consumer device links, sysfs policy, and system-sleep force suspend/resume.
- Risks: heavy lock/state complexity with `dev->power.lock`, request flags, `deferred_resume`, timers, and `irq_safe` paths; supplier reference handling depends on balanced `rpm_active`; `get_callback_ptr()` does typed field access by offset and assumes correct PM ops layout; autosuspend timing is intentionally racy around `last_busy`; many APIs rely on caller context rules.
- Study notes: follow the transition paths `__pm_runtime_* -> rpm_*`; track status values `RPM_ACTIVE/SUSPENDING/SUSPENDED/RESUMING`; note that transient callback failures are normalized into retry behavior, while nontransient failures set `runtime_error`; supplier activation happens around resume callbacks, not generically before all operations.
