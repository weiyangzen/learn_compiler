# Research: sources/bpf-next/drivers/base/power/qos.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/qos.c`
- Purpose: per-device PM QoS implementation for resume latency, latency tolerance, min/max frequency constraints, flags, notifier chains, and sysfs exposure of user-owned requests.
- Important symbols/config: `dev_pm_qos_add/update/remove_request()`, `dev_pm_qos_add/remove_notifier()`, `dev_pm_qos_expose_*()` / `hide_*()`, `dev_pm_qos_update_user_latency_tolerance()`, `dev_pm_qos_constraints_allocate()/destroy()`, and internal `apply_constraint()`. Global mutexes `dev_pm_qos_mtx` and `dev_pm_qos_sysfs_mtx` serialize core and sysfs-facing paths.
- Dependencies/integration: uses generic PM QoS core (`pm_qos_*`), frequency QoS helpers, runtime PM around flag exposure, sysfs helper functions from `sysfs.c`, and device power state storage (`dev->power.qos`).
- Risks: lifetime and locking are central. `dev->power.qos` can be `NULL`, valid, or `ERR_PTR(-ENODEV)` during teardown. User-space exposure helpers create hidden kernel-owned requests and must keep sysfs state in sync with request ownership. Latency-tolerance requests are only valid if `dev->power.set_latency_tolerance` exists.
- Study notes: separate the problem into three layers: constraint container allocation, request mutation semantics, and user-space exposure wrappers.
