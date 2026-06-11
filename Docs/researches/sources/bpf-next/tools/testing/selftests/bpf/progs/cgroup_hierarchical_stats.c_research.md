# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_hierarchical_stats.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_hierarchical_stats.c`
Implements hierarchical attach counters using a percpu hash for local state, a global hash for aggregated state, TP-BTF hook `counter`, flush hook `flusher` tied to `css_rstat_updated`/`css_rstat_flush`, and a sleepable cgroup iterator dumper. Role is advanced cgroup stats propagation coverage, with risk in manual pending-delta aggregation logic.
