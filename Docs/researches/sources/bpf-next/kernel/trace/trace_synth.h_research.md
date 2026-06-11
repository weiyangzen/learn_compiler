# Research: sources/bpf-next/kernel/trace/trace_synth.h

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_synth.h`
Purpose: shared declarations for synthetic events.

Important symbols/configuration: `SYNTH_SYSTEM`, `SYNTH_FIELDS_MAX`, `STR_VAR_LEN_MAX`; `struct synth_field` tracks field typing, offsets, signedness, string/dynamic/stack properties; `struct synth_event` embeds `dyn_event`, field arrays, dynamic-field tracking, `trace_event_class`, `trace_event_call`, and owning tracepoint/module references; `find_synth_event()` is declared.

Dependencies/integration: depends on `trace_dynevent.h` and the generic tracing event-class/call machinery. This header establishes the in-memory model synthetic-event implementation files use.

Risks: flexible/event metadata is split across parallel arrays (`fields`, `dynamic_fields`) and counters, so consistency matters. `SYNTH_FIELDS_MAX` is a hard limit visible here.

Study notes: this header is structural only; behavior lives elsewhere. It shows synthetic events are first-class dyn_events with normal trace event call/class embedding.
