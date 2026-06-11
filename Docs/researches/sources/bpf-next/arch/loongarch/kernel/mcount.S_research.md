# Research: sources/bpf-next/arch/loongarch/kernel/mcount.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/mcount.S`
Purpose: classic `_mcount` tracing entry, with optional function-graph tracer return rewriting. Important symbols are `_mcount`, `ftrace_graph_caller`, and `return_to_handler`; macros save/restore just enough state (`s0`, `ra`) to call through `ftrace_trace_function` and then possibly graph-trace. Dependencies include ftrace function pointers/stubs and pt_regs offsets for return handler temporary saves. Integration role: compiler-inserted profiling hook for non-dynamic ftrace model. Risks/study notes: graph-tracing decision checks both return and entry stubs; register assumptions are minimal and tightly coupled to LoongArch psABI call/return behavior.
