# Research: sources/bpf-next/drivers/base/power/sysfs.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/power/sysfs.c`
- Purpose: exposes PM runtime, wakeup, async-suspend, and PM QoS controls/statistics in `/sys/devices/.../power`.
- Important symbols: attribute handlers for `control`, `runtime_status`, `runtime_active_time`, `runtime_suspended_time`, `autosuspend_delay_ms`, PM QoS latency/flags, wakeup counters/timing, and debug-only `runtime_usage`, `runtime_active_kids`, `runtime_enabled`, `async`; group constructors `pm_attr_group`, `pm_runtime_attr_group`, `pm_wakeup_attr_group`, QoS groups; lifecycle helpers `dpm_sysfs_add()/remove()`, `rpm_sysfs_remove()`, `wakeup_sysfs_add()/remove()`.
- Dependencies: runtime PM APIs from `pm_runtime.h`, PM QoS core, wakeup source sysfs helpers, `CONFIG_PM_SLEEP`, `CONFIG_PM_AUTOSLEEP`, `CONFIG_PM_ADVANCED_DEBUG`.
- Integration role: user-space policy surface for runtime PM and wakeup behavior; group merge/unmerge logic mirrors whether runtime callbacks exist, whether device can wake up, and whether latency tolerance hooks are implemented.
- Risks: attribute availability is configuration- and device-state-dependent; some stores assume supporting structures exist, eg `dev->power.qos->resume_latency_req`; `wakeup_abort_count_show()` appears to expose `wakeup_count` rather than a distinct abort counter, worth validating against intent.
- Study notes: `control=on/auto` maps directly to `pm_runtime_forbid()/allow()`; negative autosuspend delay is only meaningful if `use_autosuspend` is enabled; removal paths carefully unwind merged groups in reverse order.
