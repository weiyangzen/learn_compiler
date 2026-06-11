# Research: sources/bpf-next/tools/perf/trace/beauty/seccomp.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/seccomp.c`
Formats seccomp operation and filter-flag arguments, with fallback defines for older headers lacking `SECCOMP_*` constants. It only recognizes `SET_MODE_STRICT`, `SET_MODE_FILTER`, and `FILTER_FLAG_TSYNC` in this snapshot, so newer seccomp flags will show as raw hex.
