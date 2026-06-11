# Research: sources/bpf-next/kernel/trace/trace_eprobe.c

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_eprobe.c`
- Purpose: implements event probes (“eprobes”), a dynamic event type that attaches to existing trace events and emits a derived event containing fetched fields/expressions from the source event.
- Important symbols/configuration: `struct trace_eprobe` embeds both `struct dyn_event` and `struct trace_probe`; `__trace_eprobe_create()` parses `e[:[GRP/][ENAME]] SYSTEM.EVENT ... [if FILTER]`; `enable_eprobe()` attaches an internal trigger to the source event; `print_eprobe_event()` formats emitted records; `eprobe_register()` bridges enable/disable with trace-event registration.
- Dependencies: generic dynevent API, generic trace-probe infrastructure (`trace_probe.h`, templates, kernel helpers), event filters, event triggers, and the global `ftrace_events` registry. It relies on the source event’s field metadata through `struct ftrace_event_field`.
- Integration role: eprobes are registered as a dynevent backend at `core_initcall`. They show up as their own trace event class but are driven by trigger callbacks attached to another event’s trigger list. Field definitions are generated lazily with `traceprobe_define_arg_fields()`.
- Risks and study notes: string-field extraction in `get_event_field()` is subtle and format-dependent; the `FILTER_PTR_STRING` case visibly dereferences `*(char *)addr`, which looks suspicious for pointer-valued strings and is worth checking against the expected field encoding. Trigger attachment/removal must synchronize with `tracepoint_synchronize_unregister()`. The code distinguishes “real” user-visible triggers from internal eprobe trigger objects, so normal trigger-file operations do not manage these directly.
