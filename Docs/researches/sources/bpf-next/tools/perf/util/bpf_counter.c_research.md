# Research: sources/bpf-next/tools/perf/util/bpf_counter.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_counter.c`
- Purpose: user-space dispatcher and implementation for perf's BPF-managed counters, covering three modes visible here: direct BPF program profiling, shared `bperf` leader/follower counters, and shared cgroup counters via external `bperf_cgrp_ops`.
- Important symbols/config: `struct bpf_counter`, `struct bpf_counter_ops`, `set_max_rlimit()`, `bperf_trigger_reading()`, `bpf_program_profiler_*`, `bperf_*`, `ATTR_MAP_SIZE`, global `filter_entry_cnt`. `bpf_counter__load()` selects ops from `target->bpf_str`, `target->use_bpf`, `cgrp_event_expanded`, and event-name matching.
- Dependencies/integration: deeply coupled to `evsel`, `evlist`, CPU/thread maps, cgroup targeting, libbpf skeletons (`bpf_prog_profiler`, `bperf_leader`, `bperf_follower`), and kernel-pinned BPF maps/links. `install_pe` wires perf-event FDs into BPF `PERF_EVENT_ARRAY` maps.
- Risks: heavy reliance on `assert()` for runtime invariants; many BPF object info calls ignore return values; `filter_entry_cnt` is file-global rather than per-evsel; leader reload pins/shared state via bpffs and `flock`, so stale IDs or incompatible pinned maps are operational failure points.
- Study notes: the long `bperf` comment is the architecture key. Read `bperf__load()` with `bperf_leader.bpf.c` and `bperf_follower.bpf.c` together; read `bpf_program_profiler__read()` with `bpf_prog_profiler.bpf.c`.
