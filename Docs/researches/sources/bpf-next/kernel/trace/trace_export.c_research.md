# Research: sources/bpf-next/kernel/trace/trace_export.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_export.c`
Purpose: macro-driven export layer that materializes basic ftrace trace event metadata, field descriptions, and `trace_event_call` objects from `trace_entries.h` so they are visible to tracing/perf infrastructure.

- Important symbols: stub `ftrace_event_register()`; repeated redefinition of field/entry macros; generated `struct ____ftrace_*` compile-time layout checks; generated `ftrace_event_fields_*[]`; generated `event_*` `trace_event_call` objects placed in `"_ftrace_events"`; helper `ftrace_event_is_function()`.
- Dependencies: entirely macro/template based, relying on `trace_entries.h` and tracing headers for `trace_event_call`, `trace_event_class`, filter type tags, and print format strings.
- Integration role: this file is not runtime-heavy logic; it is build-time code generation in C preprocessor form. It ensures ftrace’s built-in entry formats have field metadata and event descriptors consumable by tracefs, filters, and perf.
- Risks: changes here are fragile because the same source is included multiple times under different macro definitions. Small macro mistakes can silently corrupt generated struct layouts, field tables, or print formats across many events.
- Study notes: read it as three passes over `trace_entries.h`: one for struct/layout checking, one for field metadata arrays, and one for final `trace_event_call` definitions. The explicit `FTRACE_ENTRY_REG` override is what preserves per-event registration hooks when needed.
