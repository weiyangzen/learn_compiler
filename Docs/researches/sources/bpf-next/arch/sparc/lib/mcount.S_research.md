# Research: sources/bpf-next/arch/sparc/lib/mcount.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/mcount.S`
Function tracing/profiling entry points `_mcount` and `mcount`, with conditional support for function tracer, dynamic ftrace, and function graph tracer. Important integration symbols are `ftrace_trace_function`, `ftrace_stub`, `ftrace_caller`, `ftrace_graph_caller`, `return_to_handler`, and `prepare_ftrace_return`; code saves the register window only when non-stub callbacks are active. Risks are ABI sensitivity and extensive compile-time feature branching.
