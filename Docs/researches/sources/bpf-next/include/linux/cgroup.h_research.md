# Research: sources/bpf-next/include/linux/cgroup.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cgroup.h`
Purpose: main public cgroup core API layered atop `cgroup-defs.h`, providing globals, iteration helpers/macros, reference helpers, task/css/cgroup accessors, stats/accounting hooks, freezer hooks, namespace/path helpers, and no-op stubs when `CONFIG_CGROUPS` is off. It integrates with nearly every subsystem touching task containment or resource accounting, and risks center on subtle synchronization rules spelled out in comments/macros (`task_css_set_check`, RCU vs `cgroup_mutex`, descendant iteration guarantees).
