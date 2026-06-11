# Research: sources/bpf-next/include/linux/cgroup-defs.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cgroup-defs.h`
Purpose: foundational cgroup type definitions for both v1/v2 internals: subsystem IDs, flags, core structs (`cgroup`, `cgroup_root`, `cgroup_subsys_state`, `css_set`, `cftype`, `cgroup_subsys`), rstat/freezer helpers, and socket-cgroup data. It depends on a large slice of scheduler, RCU, kernfs-adjacent, BPF, and PSI infrastructure; integration role is the structural backbone of cgroup core, and study should focus on config-gated shape changes, lifetime rules documented inline, and the many counters/lists that require strict locking/RCU discipline.
