# Research: sources/bpf-next/tools/lib/api/fs/tracing_path.c

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fs/tracing_path.c`
- Purpose: build tracefs/debugfs tracing paths and provide helpers for opening event directories and rendering tracepoint-open errors.
- Important symbols: static `tracing_path`, `tracing_path_mount()`, `tracing_path_set()`, `get_tracing_file()`, `get_events_file()`, `tracing_events__opendir()`, `tracing_path__strerror_open_tp()`.
- Dependencies: `fs.h`, `tracing_path.h`, directory APIs, `str_error_r`, `asprintf`.
- Integration role: centralizes “where is tracing mounted?” logic for perf-style tracepoint consumers.
- Risks: `tracing_events__opendir()` frees with `put_events_file(path)` even though `path` came from `get_tracing_file()`, which works only because both wrappers call `free`; error rendering depends on global mutable `tracing_path`.
- Study notes: fallback order is tracefs first, then debugfs `/tracing`; error text is intentionally user-facing.
