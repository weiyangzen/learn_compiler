# Research: sources/bpf-next/kernel/trace/trace_dynevent.h

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_dynevent.h`
- Purpose: defines the generic dynamic-event backend interface and helper types/macros.
- Important symbols/configuration: `struct dyn_event_operations` is the backend vtable; `struct dyn_event` is the list node embedded in concrete event types; `dyn_event_init()`, `dyn_event_add()`, `dyn_event_remove()`, and iteration macros `for_each_dyn_event*`; builder helpers for `struct dynevent_cmd`, `dynevent_arg`, and `dynevent_arg_pair`.
- Dependencies: kernel list/seq_file/mutex infrastructure plus `trace.h` for event types and locking expectations.
- Integration role: this header is the contract that lets concrete dynamic event implementations register with `trace_dynevent.c` and share command-generation helpers.
- Risks and study notes: `dyn_event_add()` marks `call->flags |= TRACE_EVENT_FL_DYNAMIC`, so backend authors must only add fully initialized event calls. The helper comments are important because event creation/removal occurs under `event_mutex`, while `create()` is special-cased in the implementation.
