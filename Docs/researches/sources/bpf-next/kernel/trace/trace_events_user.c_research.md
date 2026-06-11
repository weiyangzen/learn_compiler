# Research: sources/bpf-next/kernel/trace/trace_events_user.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_events_user.c`
Purpose: implements `user_events`, a tracefs/dyn_event ABI that lets userspace define trace events dynamically, map enable bits into process memory, and emit payloads into ftrace/perf through tracepoints.

- Important symbols: `struct user_event_group`, `struct user_event`, `struct user_event_enabler`, `struct user_event_mm`, `struct user_event_refs`; registration and parsing via `user_event_parse_cmd()` / `user_event_parse()`; write path `user_events_write_core()`; ioctl handlers `DIAG_IOCSREG`, `DIAG_IOCSDEL`, `DIAG_IOCSUNREG`; visibility and lifetime helpers `user_event_reg()`, `update_enable_bit_for()`, `destroy_user_event()`.
- ABI/configuration details: event descriptions are capped by `MAX_EVENT_DESC`; global event cap `max_user_events` is exposed as sysctl `kernel.user_events_max`; tracefs endpoints are `user_events_data` and `user_events_status`; persistent dyn-events use `USER_EVENT_REG_PERSIST`, multi-format naming uses `USER_EVENT_REG_MULTI_FORMAT`.
- Dependencies: tracing core (`trace_event_call`, dyn_events, tracefs), tracepoints, perf hooks, user memory management (`pin_user_pages_remote`, `fixup_user_fault`, `mmap_*lock`), task/mm lifetime handling, and RCU for per-file event refs plus global mm/enabler tracking.
- Integration role: it turns userspace event definitions into ordinary trace events with generated fields/print formats, and it reflects kernel enablement state back into user memory so user processes can cheaply skip disabled event writes.
- Risks: complex lifetime/concurrency model. Event refs span file lifetime, enablers span mm lifetime, and delayed destroy exists because trace event call removal cannot always happen synchronously. Faulting enable bits is asynchronous and retried; freeing while a fault worker is in flight depends on `ENABLE_VAL_FAULTING_BIT` / `ENABLE_VAL_FREEING_BIT`. Parser strictness matters because field layout becomes ABI for payload validation.
- Study notes: useful call chain is “ioctl reg -> parse/create/find event -> add per-file ref -> install enabler -> userspace writes index+payload -> `user_event_ftrace()` / `user_event_perf()`.” The field parser only accepts a constrained type set plus `__data_loc` / `__rel_loc`, and validators enforce bounds/null termination for dynamic string-like fields.
