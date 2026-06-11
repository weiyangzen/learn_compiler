# Research: sources/bpf-next/tools/perf/util/bpf_skel/func_latency.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/func_latency.bpf.c`
- Purpose: BPF histogram/stat collector for function or raw-tracepoint latency.
- Important symbols/config: maps `functime`, `cpu_filter`, `task_filter`, `latency`; globals `enabled`, `total/count/max/min`; rodata flags for filters and bucket configuration.
- Dependencies/integration: controlled entirely by `bpf_ftrace.c`.
- Risks: `task_filter` keys use low 32 bits of `bpf_get_current_pid_tgid()`; histogram bucket logic depends on synced constants with `util/ftrace.h`; nested calls/events overwrite start timestamps.
- Study notes: `update_latency()` has two bucket modes: explicit range buckets and logarithmic buckets.
