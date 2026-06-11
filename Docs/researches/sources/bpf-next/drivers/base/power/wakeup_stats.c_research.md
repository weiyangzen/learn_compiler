# Research: sources/bpf-next/drivers/base/power/wakeup_stats.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/power/wakeup_stats.c`
- Purpose: creates per-wakeup-source sysfs devices under class `"wakeup"` exposing counters and timing data.
- Important symbols: attribute generators via `wakeup_attr()` macro for counts; computed timing attributes `active_time_ms`, `total_time_ms`, `max_time_ms`, `last_change_ms`, `prevent_suspend_time_ms`; device factory `wakeup_source_device_create()`; exported hooks `wakeup_source_sysfs_add()`, `pm_wakeup_source_sysfs_add()`, `wakeup_source_sysfs_remove()`; class init `wakeup_sources_sysfs_init()`.
- Dependencies: wakeup source objects from `wakeup.c`, generic device/class core, postcore init.
- Integration role: complements `power/` attributes by giving each wakeup source its own device node, including “virtual” wakeup sources not tied to a normal device path.
- Risks: readers access `wakeup_source` fields without taking `ws->lock`, so values are approximate snapshots; sysfs device lifetime depends on `ws->dev` ownership and unregister discipline.
- Study notes: `device_set_pm_not_required(dev)` avoids recursive PM sysfs creation on the synthetic stats devices; per-source device names are `wakeup%d` using `ws->id`.
