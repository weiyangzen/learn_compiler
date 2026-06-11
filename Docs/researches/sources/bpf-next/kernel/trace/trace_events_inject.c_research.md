# Research: sources/bpf-next/kernel/trace/trace_events_inject.c

Source group: `group-003949-74a0fde7a3d6`
Grouped report: `Docs/researches/groups/group-003949-74a0fde7a3d6_research.md`

## `sources/bpf-next/kernel/trace/trace_events_inject.c`
Purpose: provides a tracefs write path that lets users inject arbitrary trace event instances by specifying field assignments as text, then serializing them into an event payload and committing them to the trace buffer.

Important symbols/configuration:
- Buffer commit path: `trace_inject_entry()`.
- Text parsing: `parse_field()` parses `field=value` or `field="string"` pairs and resolves `ftrace_event_field`.
- Entry layout helpers: `trace_get_entry_size()`, `trace_alloc_entry()`, `parse_entry()`.
- User-facing file ops: `event_inject_write()`, `event_inject_read()`, `event_inject_fops`.
- Special handling marker: `INJECT_STRING` for pointer-string fields that cannot be meaningfully injected as inline storage.

Dependencies:
- Depends on tracing core metadata and event-field descriptors from `trace.h`.
- Uses `trace_find_event_field()`, `trace_get_fields()`, `tracing_generic_entry_update()`, and trace-event buffer reserve/commit APIs.
- Protected by `event_mutex` when resolving the target `trace_event_file`.

Integration role:
- Acts as a userspace-to-ring-buffer bridge for existing trace event definitions.
- Reuses the event’s field metadata to construct a raw record matching that event’s ABI/layout, including dynamic-string encodings for `FILTER_DYN_STRING` and `FILTER_RDYN_STRING`.

Risks:
- Parser is intentionally limited: only simple numeric literals and quoted strings; malformed spacing/quoting returns errors.
- It rejects function fields and forbids numeric writes into string fields, but relies on field metadata correctness for layout safety.
- Dynamic strings cause `krealloc()` growth while parsing; failure paths are straightforward but easy to audit for partial updates.
- Pointer-string fields are replaced with a constant placeholder rather than a real pointed-to buffer, so behavior is intentionally lossy for those field types.
- No read support; interface is write-only by design (`event_inject_read()` returns `-EPERM`).

Study notes:
- The main mental model is “parse textual assignments into the event’s native binary layout”.
- `parse_entry()` is the central function; inspect how it branches across static strings, dynamic strings, relative dynamic strings, pointer strings, and fixed-size numeric fields.
