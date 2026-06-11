# Research: sources/bpf-next/tools/perf/util/cputopo.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cputopo.c`
- Purpose: builds higher-level CPU, NUMA, and hybrid-PMU topology summaries from sysfs and PMU metadata.
- Important symbols/config: `cpu_topology__new/delete`, `online_topology`, `cpu_topology__smt_on`, `cpu_topology__core_wide`; `numa_topology__new/delete`; `hybrid_topology__new/delete`.
- Dependencies: sysfs mountpoint, `perf_cpu_map`, PMU enumeration (`perf_pmus__scan_core`), uname checks for die-topology support, and `zalloc`.
- Integration role: provides topology abstractions for scheduling/aggregation/report logic, especially around SMT completeness, package/die/core groupings, NUMA node memory, and hybrid CPU classes.
- Risks: topology strings are deduplicated by raw string equality, so ABI formatting changes could affect uniqueness; die support is architecture/path gated; failures in the middle of sysfs traversal tear down the whole topology object.
- Study notes: `cpu_topology__core_wide` checks whether user-selected CPUs either include all SMT siblings of a core or none, which is a useful semantic flag for record configuration.
