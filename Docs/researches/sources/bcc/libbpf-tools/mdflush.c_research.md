# Research: sources/bcc/libbpf-tools/mdflush.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/mdflush.c`
- **Purpose:** CLI frontend for the md flush tracer; loads the skeleton, selects probe type, polls events, and prints a live table.
- **Important symbols/configuration:** `-v` controls libbpf debug logging; `fentry_can_attach("md_flush_request", NULL)` decides whether to disable the kprobe or fentry program; perf buffering uses `PERF_BUFFER_PAGES=16` and `PERF_POLL_TIMEOUT_MS=100`.
- **Dependencies/integration/risks:** Depends on `mdflush.skel.h`, `trace_helpers.h`, perf-buffer APIs, and the shared `struct event` layout. Integration role is standard libbpf tool orchestration. Risk notes: the error message after `perf_buffer__new()` prints `err` even though that call does not set it, and output is lossy under sustained load because dropped events are only reported, not recovered.
