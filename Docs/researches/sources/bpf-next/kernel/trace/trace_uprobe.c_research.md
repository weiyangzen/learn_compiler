# Research: sources/bpf-next/kernel/trace/trace_uprobe.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/trace/trace_uprobe.c`
- Purpose: dynamic tracing backend for uprobes/uretprobes, including tracefs command parsing, event registration, argument fetching from userspace state, trace printing, and perf/BPF integration.
- Important symbols: `struct trace_uprobe` combines dyn-event state, `uprobe_consumer`, backing file/path, offset, per-cpu hit counter, and `trace_probe`; `__trace_uprobe_create()` parses `p|r[:grp/event] path:offset[%return][(ref)] [FETCHARGS]`; `uprobe_dispatcher()`/`uretprobe_dispatcher()` drive runtime delivery.
- Dependencies/config: builds on `trace_probe`, dyn-events, uprobes, tracefs seq/file ops, and optionally `CONFIG_PERF_EVENTS`/`CONFIG_BPF_EVENTS`. Per-cpu scratch storage is managed by `uprobe_buffer_*()`. Fetching depends on arch register helpers and user memory accessors.
- Integration role: exposes `uprobe_events` and `uprobe_profile` tracefs files, turns command strings into trace event calls, and fan-outs a single probe hit to trace consumers, perf consumers, and BPF programs.
- Risks: command parsing is permissive but complex around `:` in paths, `%return`, and reference counters; per-cpu buffer sizing is capped at `PAGE_SIZE`, so large fetched payloads truncate; duplicate-event and ref-counter validation must prevent conflicting registrations.
- Study notes: the core runtime path is `uprobe_dispatcher()` → `prepare_uprobe_buffer()` → trace/perf emitters. For event lifecycle, study `alloc_trace_uprobe()`, `register_trace_uprobe()`, `probe_event_enable()/disable()`, and the tracefs create/delete path.
