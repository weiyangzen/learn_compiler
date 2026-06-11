# Research: sources/bpf-next/tools/perf/util/bpf_skel/sample_filter.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/sample_filter.bpf.c`
- Purpose: perf-event BPF program that evaluates a userspace-provided filter expression against perf sample data.
- Important symbols/config: maps `filters`, `event_hash`, `idx_hash`, `dropped`; rodata `use_idx_hash`; helper `perf_get_sample()` and macro `CHECK_RESULT`; main program `perf_sample_filter`.
- Dependencies/integration: relies on kernel `bpf_perf_event_data_kern` layout from `vmlinux.h` and filter entries from userspace.
- Risks: expression language is simple and order-sensitive; grouping is only OR-like within explicit groups via `GROUP_BEGIN/END`; unsupported terms return zero, which can silently affect comparisons.
- Study notes: `use_idx_hash` switches between one global filter and per-(tgid,event) filter selection.
