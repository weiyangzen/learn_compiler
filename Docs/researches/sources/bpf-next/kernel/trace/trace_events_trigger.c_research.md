# Research: sources/bpf-next/kernel/trace/trace_events_trigger.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_events_trigger.c`
Purpose: core infrastructure for trace event triggers, including trigger command registration, parsing, per-event trigger execution, deferred post-trigger handling, filter attachment, and lifecycle management for `struct event_trigger_data`.

- Important symbols: global command registry `trigger_commands`; deferred free machinery `trigger_kthread`, `trigger_data_free_list`, `trigger_data_free()`; execution paths `event_triggers_call()` and `event_triggers_post_call()`; generic helpers such as `event_trigger_parse()`, `event_trigger_separate_filter()`, `trigger_data_alloc()`, `set_trigger_filter()`, `register_trigger()`, `try_unregister_trigger()`.
- Built-in trigger commands visible here: `traceon`, `traceoff`, optional `snapshot`, optional `stacktrace`, and cross-event enable/disable triggers (`ENABLE_EVENT_STR`, `DISABLE_EVENT_STR`, plus hist variants when enabled elsewhere). These are registered by `register_trigger_cmds()`.
- Dependencies: heavy coupling to tracing core via `trace.h`, `trace_event_file`, `trace_event_enable_disable()`, event filters, RCU trigger lists, tracefs file operations, and `tracepoint_synchronize_unregister()` for safe deferred destruction.
- Integration role: this is the parser/executor behind each event’s `trigger` file. It bridges user text commands in tracefs to `event_command` implementations, manages trigger mode bits on events, and coordinates with tracepoint handlers so triggers can run inline or be deferred until after event commit.
- Risks: concurrency is central. Trigger lists are RCU-walked from tracepoint context while registration/removal is serialized by `event_mutex`; misusing `ref`, `tm_ref`, or filter replacement would race with active probes. Deferred freeing is intentionally boot-aware and falls back to synchronous draining on kthread creation failure. Named triggers share state, so pause/unpause semantics affect all same-name peers.
- Study notes: the generic path is “parse text -> build `event_trigger_data` -> optional count/filter -> register via `cmd_ops` -> execute from `event_triggers_call()`.” For feature work, the `struct event_command` contract is the extension point; `event_trigger_parse()` plus `register_trigger()` covers the common case.
