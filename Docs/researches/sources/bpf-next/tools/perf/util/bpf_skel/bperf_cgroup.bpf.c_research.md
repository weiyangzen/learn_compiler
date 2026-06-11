# Research: sources/bpf-next/tools/perf/util/bpf_skel/bperf_cgroup.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_cgroup.bpf.c`
- Purpose: shared BPF program that reads a single shared perf-event set and accumulates per-cgroup counters.
- Important symbols/config: maps `events`, `cgrp_idx`, `prev_readings`, `cgrp_readings`; CO-RE handling for old/new cgroup layouts; rodata `num_events`, `num_cpus`, `use_cgroup_v2`; programs `on_cgrp_switch` and `trigger_read`.
- Dependencies/integration: driven by `bpf_counter_cgroup.c`, which sizes maps and fills `cgrp_idx`; uses cgroup ancestry to attribute counts to all matching ancestor cgroups.
- Risks: nested loops bounded by `BPERF_CGROUP__MAX_EVENTS` and `MAX_LEVELS` must stay verifier-safe; if `perf_subsys_id` detection or cgroup layout probing fails, attribution breaks.
- Study notes: key behavior is delta-based accounting from shared hardware counters, not direct per-cgroup PMU multiplexing.
