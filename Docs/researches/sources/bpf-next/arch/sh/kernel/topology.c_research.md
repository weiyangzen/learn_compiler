# Research: sources/bpf-next/arch/sh/kernel/topology.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/topology.c`
- Purpose: exports basic CPU topology and registers per-CPU devices; `cpu_core_map[]` is populated by `arch_update_cpu_topology()`, and `topology_init()` registers CPUs in sysfs.
- Integration: currently very coarse: `cpu_coregroup_map()` returns `cpu_possible_mask` for every CPU. Risk/study: topology reporting is intentionally simplistic and should not be read as accurate package/core discovery.
