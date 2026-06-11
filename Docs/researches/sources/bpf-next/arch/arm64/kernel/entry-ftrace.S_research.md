# Research: sources/bpf-next/arch/arm64/kernel/entry-ftrace.S

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/entry-ftrace.S`
Purpose: arm64 assembly trampolines for function tracing, dynamic ftrace with args/direct calls, and function graph tracing.

Important symbols/configuration:
- Main dynamic ftrace entry: `ftrace_caller`.
- Direct-call support: `ftrace_caller_direct`, `ftrace_stub_direct_tramp`.
- Legacy/static tracing path: `_mcount`, alternate `ftrace_caller`, `ftrace_graph_caller`.
- Function graph return hook: `return_to_handler`.
- Config split: `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_FUNCTION_GRAPH_TRACER`.

Dependencies:
- Uses `struct ftrace_regs` layout offsets (`FREGS_*`), function-trace ops structures, and generic ftrace/graph callbacks.
- Must respect arm64 ABI and shadow call stack (`x18`) expectations.

Integration role:
- Converts compiler-inserted patch sites or `_mcount` calls into runtime tracing callbacks while preserving original register/stack semantics closely enough for tracing and backtraces.

Risks:
- Highly ABI-sensitive: callsite LR/PC/SP frame construction must match patch-site conventions exactly.
- Direct-call path intentionally bypasses full save/restore in the early fast path.
- Backtrace correctness is best-effort until synthetic frame records are established.

Study notes:
- There are effectively two implementations in one file: modern patchable-entry ftrace-with-args and older `_mcount`-style tracing.
- The comments are unusually valuable here; they explain calling convention assumptions better than the code alone.
