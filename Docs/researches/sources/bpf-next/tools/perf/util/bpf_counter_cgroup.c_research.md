# Research: sources/bpf-next/tools/perf/util/bpf_counter_cgroup.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_counter_cgroup.c`
- Purpose: perf-side loader/runtime for shared BPF counters aggregated per cgroup.
- Important symbols/config: `cgrp_switch_attr` uses `PERF_COUNT_SW_CGROUP_SWITCHES`; globals `cgrp_switch` and `skel`; `setup_rodata()` sizes maps from `nr_cgroups` and event count; `test_max_events_program_load()` checks verifier headroom against `BPERF_CGROUP__MAX_EVENTS`.
- Dependencies/integration: depends on `bperf_cgroup.bpf.c`, `evlist` layout where entries are grouped by cgroup, `read_cgroup_id()`, CPU maps, and BPF test-run support for `trigger_read`.
- Risks: process-global state means one shared skeleton for all evsels; assumes `evlist_size % nr_cgroups == 0`; only `core.idx == 0` evsel performs sync/read/destroy; silent degradation if test-run unsupported (`warning`, not hard failure).
- Study notes: follow `bperf_load_program()` for the one-time setup path, especially how one physical perf event set is shared and indexed into BPF maps.
