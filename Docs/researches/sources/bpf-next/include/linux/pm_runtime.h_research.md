# Research: sources/bpf-next/include/linux/pm_runtime.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pm_runtime.h`
Exposes the runtime PM API surface, including workqueue entry points, state predicates, autosuspend helpers, usage-counter operations, guard macros, and the `DEFINE_RUNTIME_DEV_PM_OPS` family for dev_pm_ops wiring. It depends on `struct device` power fields, PM core internals, `CONFIG_PM`, and `CONFIG_PM_SLEEP`; many helpers are thin wrappers around `__pm_runtime_idle/suspend/resume` with explicit flag composition (`RPM_*`). Integration role is large: drivers use this header to coordinate probe/remove, autosuspend, device links, supplier handling, and system-sleep bridging; study notes are that return codes are subtle, `pm_runtime_get_sync()` keeps the usage count incremented on failure, and the RAII/ACQUIRE macros only help if callers still check `PM_RUNTIME_ACQUIRE_ERR()`.
