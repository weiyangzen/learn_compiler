# Research: sources/bpf-next/drivers/cpufreq/cpufreq_userspace.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_userspace.c`
- Purpose: governor allowing userspace to set an explicit target frequency through `scaling_setspeed`.
- Important symbols: `struct userspace_policy`, `cpufreq_set()`, `show_speed()`, governor callbacks `*_init/start/stop/limits`.
- Control logic: `store_setspeed` captures the requested speed and calls `__cpufreq_driver_target()` under a governor-private mutex; `limits()` re-clamps the saved request against new min/max.
- Dependencies: cpufreq core sysfs/governor infrastructure and driver `target`/`target_index`.
- Integration role: stateful governor with per-policy `governor_data`; works only through explicit userspace writes instead of autonomous heuristics.
- Risks: `is_managed` protects against target requests outside active governor lifetime. Local locking must coexist with core `policy->rwsem`; the code assumes caller-side policy serialization for `governor_data` teardown.
- Study notes: this is the only governor here exposing `store_setspeed`/`show_setspeed`, which is why `cpufreq.c` checks those callbacks for `scaling_setspeed`.
