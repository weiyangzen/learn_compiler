# Research: sources/bpf-next/tools/perf/util/bpf_skel/syscall_summary.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/syscall_summary.h`
- Purpose: shared key/stat structs and aggregation mode enum for syscall summary.
- Important symbols/config: `enum syscall_aggr_mode`, `struct syscall_key`, `struct syscall_stats`.
- Dependencies/integration: shared by BPF and userspace consumers.
- Risks: `cpu_or_tid` multiplexes two meanings depending on aggregation mode.
- Study notes: `squared_sum` exists to support variance/stddev computation in userspace.
