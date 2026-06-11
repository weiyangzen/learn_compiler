# Research: sources/bpf-next/arch/arm/kernel/topology.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/topology.c`
Builds CPU topology and scheduler capacity data for ARM, especially heterogeneous systems. `parse_dt_topology()` reads DT CPU nodes, prefers `topology_parse_cpu_capacity()`, otherwise falls back to `table_efficiency` plus `clock-frequency`, computes `middle_capacity`, and `update_cpu_capacity()` programs scheduler scale; `store_cpu_topology()` decodes MPIDR into thread/core/package IDs and updates sibling masks. Dependencies include OF, scheduler topology APIs, MPIDR helpers, and `arch_topology`; risks are heuristic fallback capacity estimation, reliance on DT completeness, and per-CPU capacity being a boot-time derived approximation unless explicit DT capacity data exists.
