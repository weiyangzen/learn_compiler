# Research: sources/bpf-next/kernel/trace/trace_entries.h

Source group: `group-003947-b6be74a3e82c`
Grouped report: `Docs/researches/groups/group-003947-b6be74a3e82c_research.md`

## `sources/bpf-next/kernel/trace/trace_entries.h`
- Purpose: declarative source of trace record layouts and format metadata for core tracing events. It is consumed multiple times with different macro definitions to generate C structs and event declarations.
- Important symbols/configuration: `FTRACE_ENTRY*` blocks define on-buffer records such as `ftrace_entry`, `ctx_switch_entry`, `stack_entry`, `print_entry`, `trace_branch`, `hwlat_entry`, `osnoise_entry`, and `timerlat_entry`. Field macros (`__field`, `__array`, `__dynamic_array`, `__field_desc*`, `__stack_array`) encode both in-memory layout and format-file exposure.
- Dependencies: the macro environment supplied by `trace.h`; some entries depend on config such as `CONFIG_FUNCTION_GRAPH_RETADDR` and `CONFIG_FUNCTION_GRAPH_RETVAL`, which change record layout and printed fields.
- Integration role: this file is the schema/ABI description for the trace ring buffer and the generated event-format files for the built-in ftrace event types.
- Risks and study notes: because the same file drives both structure layout and user-visible format descriptions, changes here are ABI-sensitive. The `kernel_stack` compatibility comment in `trace.h` matters for `__stack_array`. `FTRACE_ENTRY_DUP` creates alternate format exposure without a second struct, which is easy to miss when mapping event names to record types.
