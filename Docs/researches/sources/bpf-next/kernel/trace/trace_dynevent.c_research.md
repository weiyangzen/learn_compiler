# Research: sources/bpf-next/kernel/trace/trace_dynevent.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_dynevent.c`
- Purpose: implements the generic dynamic-event control plane behind the `dynamic_events` tracefs file and the shared command-building helpers for dynamic event types.
- Important symbols/configuration: `dyn_event_register()` registers a dynamic-event backend; `dyn_event_create()` and `dyn_event_release()` create/remove events; `dyn_events_release_all()` bulk-removes; `dyn_event_list` is the global list used by the seq_file reader. The tracefs file is created by `init_dynamic_event()` with `dynamic_events_ops`.
- Dependencies: trace core globals (`event_mutex`, `ftrace_events`, `trace_event_sem`), tracefs/debugfs helpers, command parsing via `trace_parse_run_command()`, and the local interface types from `trace_dynevent.h`.
- Integration role: every dynamic event family (kprobe, eprobe, synthetic, etc.) plugs in through `struct dyn_event_operations`. This file centralizes lifecycle locking, enumeration, security checks (`security_locked_down(LOCKDOWN_TRACEFS)`), and string-command dispatch.
- Risks and study notes: matching/removal semantics depend on each backend’s `match()` implementation. `create_dyn_event()` interprets leading `-` or `!` as removal commands, but actual parsing in `dyn_event_release()` is stricter and backend-dependent. Bulk deletion on open with `O_TRUNC` can fail with `-EBUSY` if any event is still referenced.
