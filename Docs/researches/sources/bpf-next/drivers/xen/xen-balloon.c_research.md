# Research: sources/bpf-next/drivers/xen/xen-balloon.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-balloon.c`
- Purpose: Xen balloon frontend that tracks target memory from XenStore and exposes balloon control/state through sysfs.
- Important symbols/configuration: watcher on `memory/target`, sysfs attributes `target`, `target_kb`, delays/retry counters, and informational `current_kb`/`low_kb`/`high_kb`.
- Dependencies/integration: uses XenStore notifications, global `balloon_stats` and `balloon_set_new_target()` from Xen balloon core, and registers a dedicated system bus/class named `xen_memory`.
- Risks: target calculation includes a one-time `target_diff` adjustment for non-PV/non-initial domains based on `static-max`; if misunderstood, balloon behavior looks surprising. Sysfs writes are privileged but feed directly into memory-target changes.
- Study notes: most policy is in `watch_target()`, not in the sysfs path. `xen_balloon_init()` simply registers the sysfs device and defers watch registration until XenStore is ready.
