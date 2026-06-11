# Research: sources/bpftool/src/perf.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/perf.c`
- Purpose: Implements `bpftool perf show/list`, scanning `/proc/*/fd` for perf-event-backed BPF attachments.
- Important symbols/configuration: `has_perf_query_support()`, `show_proc()`, `print_perf_json()`, `print_perf_plain()`, and cached `perf_query_supported`.
- Dependencies/integration: Uses `bpf_task_fd_query()` and procfs traversal; output is independent of map/prog modules except for shared CLI globals.
- Risks and study notes: Feature detection relies on a failing probe expecting `ENOTSUPP`; large `/proc` walks can be expensive; only recognized `fd_type` cases are rendered meaningfully.
