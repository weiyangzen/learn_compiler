# Research: sources/bpf-next/tools/perf/perf-sys.h

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf-sys.h`
Purpose: tiny syscall wrapper header for `perf_event_open(2)`.

Important symbols/configuration:
- `sys_perf_event_open()` calls `syscall(__NR_perf_event_open, ...)`.
- Forward-declares `struct perf_event_attr`.

Dependencies:
- Linux syscall numbers and basic POSIX headers.

Integration role:
- Shared low-level wrapper for places that need direct kernel perf event creation.

Risks:
- Assumes `__NR_perf_event_open` is available from included headers for the build target.

Study notes:
- Minimal abstraction; perf mostly uses richer helpers elsewhere.
