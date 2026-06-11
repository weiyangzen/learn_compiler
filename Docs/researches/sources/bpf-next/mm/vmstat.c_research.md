# Research: sources/bpf-next/mm/vmstat.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/mm/vmstat.c`
- Purpose: core VM accounting backend for zone/node/global counters, per-CPU event accumulation, NUMA stats, fragmentation metrics, and `/proc`/`debugfs` reporting. Major symbols are `vm_zone_stat[]`, `vm_node_stat[]`, `vm_numa_event[]`, per-CPU `vm_event_states`, and the stat-threshold logic (`calculate_*_threshold()`, `refresh_zone_stat_thresholds()`).
- Integration: heavily config-gated (`CONFIG_SMP`, `CONFIG_NUMA`, `CONFIG_PROC_FS`, `CONFIG_COMPACTION`, `CONFIG_VM_EVENT_COUNTERS`); exports the page-state mutators used by the rest of MM (`mod_*_page_state`, `inc_*`, `dec_*`), installs CPU-hotplug hooks, creates `buddyinfo`/`pagetypeinfo`/`vmstat`/`zoneinfo`, and runs periodic flushing on `mm_percpu_wq`.
- Risks/study notes: correctness depends on subtle preemption/IRQ rules around per-CPU diffs; counters are intentionally approximate until folded; some proc/debug output reads locklessly with `data_race()` for diagnostics only; negative totals are possible transiently and explicitly tolerated for a few stats; NUMA stat toggling clears counters and flips a static branch.
