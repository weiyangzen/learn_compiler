# Research: sources/bcc/examples/tracing/setuid_monitor.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/setuid_monitor.py`
Purpose: tracepoint-based monitor for `syscalls:sys_enter_setuid` that emits PID/UID/timestamp/command through a perf buffer. It is a straightforward example of `TRACEPOINT_PROBE` plus `BPF_PERF_OUTPUT`.

Important symbols/configuration: `struct data_t` is the user/kernel ABI for events; `args->uid` comes from the tracepoint format contract mentioned in comments. `print_event()` decodes `b["events"].event(data)` and prints time in seconds from boot nanoseconds.

Dependencies/integration/risk/study notes: depends on the kernel tracepoint schema staying compatible with `args->uid`; unlike kprobes, that schema is relatively stable and self-describing under tracingfs. It does no filtering, so system-wide setuid activity can produce many events.
