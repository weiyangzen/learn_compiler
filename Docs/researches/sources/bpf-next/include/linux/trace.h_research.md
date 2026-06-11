# Research: sources/bpf-next/include/linux/trace.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/trace.h`
- Purpose: small top-level tracing API for trace exports and trace-array printing helpers.
- Important symbols/configuration: `struct trace_export` describes an external consumer of ftrace output; `TRACE_EXPORT_*` flags select what to export. Under `CONFIG_TRACING`, helpers exist to register exports, print into a named trace array, and manage osnoise hooks.
- Dependencies: relies on tracing core types like `struct trace_array`; config-gated.
- Integration role: extension point for routing ftrace output beyond the default ring buffer and for writing ad hoc strings into specific tracing instances.
- Risks: no-op or `-EINVAL` stubs under !`CONFIG_TRACING` can hide missing tracing support at build time; export callback receives raw trace bytes, so format compatibility matters.
- Study notes: `trace_array_puts()` preserves callsite IP via `_THIS_IP_`; `register_ftrace_export()` is the main opt-in hook.
