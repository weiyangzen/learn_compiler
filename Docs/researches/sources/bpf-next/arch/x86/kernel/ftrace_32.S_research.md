# Research: sources/bpf-next/arch/x86/kernel/ftrace_32.S

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/ftrace_32.S`
- Purpose: 32-bit assembly trampolines for ftrace entry, regs-saving callbacks, direct-call trampoline, and function-graph return redirection.
- Key entrypoints: `__fentry__`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_stub_direct_tramp`, `ftrace_graph_caller`, and `return_to_handler`.
- Calling convention details: `ftrace_caller` synthesizes callback arguments from the callsite stack (`ip`, parent IP, `function_trace_op`, optional regs pointer `NULL`); `ftrace_regs_caller` builds a `pt_regs`-like frame on the stack before calling the stub.
- Configuration sensitivity: frame-pointer support changes stack layout via `MCOUNT_FRAME`; `CONFIG_FUNCTION_GRAPH_TRACER` adds graph-specific entry/return glue.
- Integration role: C code patches `ftrace_call` / `ftrace_graph_call`, and expects exact labels and stack semantics from this file.
- Risk/study note: this code is highly stack-layout-sensitive; comments are worth following instruction-by-instruction when debugging 32-bit tracing or unwinding issues.
