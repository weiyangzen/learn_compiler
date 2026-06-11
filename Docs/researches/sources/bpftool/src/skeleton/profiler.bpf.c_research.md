# Research: sources/bpftool/src/skeleton/profiler.bpf.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/skeleton/profiler.bpf.c`
- Purpose: eBPF fentry/fexit profiler that snapshots hardware perf counters on entry and accumulates deltas on exit.
- Important symbols/configuration: Maps `events`, `fentry_readings`, `accum_readings`, `counts`; rodata `num_cpu`/`num_metric`; `fentry_XXX`, `fexit_XXX`, and `fexit_update_maps()`.
- Dependencies/integration: Loaded and parameterized by `prog.c` profile mode; relies on `bpf_perf_event_read_value()`.
- Risks and study notes: Hard cap `MAX_NUM_METRICS 4` must match userspace limits; key layout for `events` is `cpu + metric * num_cpu`; missing reads silently return `0`, favoring robustness over strict diagnostics.
