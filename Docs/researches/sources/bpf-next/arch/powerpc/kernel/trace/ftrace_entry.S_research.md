# Research: sources/bpf-next/arch/powerpc/kernel/trace/ftrace_entry.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace_entry.S`
- Purpose: generic/modern ftrace assembly callers for regs and non-regs modes, direct calls, out-of-line stubs, livepatch handoff, and graph return hijacking.
- Important symbols/config: macros `ftrace_regs_entry/exit/func`, symbols `ftrace_regs_caller`, `ftrace_caller`, `ftrace_stub`, `ftrace_stub_direct_tramp`, livepatch-only `livepatch_handler`, graph `return_to_handler`, and optional OOL stub reservation block. Config switches include `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `...WITH_DIRECT_CALLS`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`, `CONFIG_LIVEPATCH_64`, and `CONFIG_FUNCTION_GRAPH_TRACER`.
- Integration/risk/study notes: this is the ABI bridge between compiler-inserted profiling points and C ftrace core. Highest-risk areas are NIP/LR reconstruction for out-of-line stubs, direct-call detection through saved `orig_gpr3`, and livepatch’s no-stack-frame transition logic.
