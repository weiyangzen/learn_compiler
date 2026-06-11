# Research: sources/bpf-next/arch/x86/kernel/ftrace_64.S

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/ftrace_64.S`
- Purpose: 64-bit ftrace assembly implementation for dynamic/static tracing, regs-saving callbacks, direct-call support, and function-graph return handling.
- Key macros/symbols: `save_mcount_regs`, `restore_mcount_regs`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_call`, `ftrace_regs_call`, `ftrace_stub`, `ftrace_stub_graph`, `return_to_handler`, plus end/op-pointer labels consumed by C trampoline code.
- Stack/register model: `save_mcount_regs` builds a `pt_regs`-compatible frame, preserves frame-pointer chains when enabled, fills callback args in `%rdi/%rsi/%rdx/%rcx`, and allows handlers to rewrite saved `RIP`.
- Dynamic direct-call path: `ftrace_regs_caller` checks `ORIG_RAX`; nonzero values encode direct-call behavior, including a special odd-bit case and a tail-call-like path with RSB rebalance logic.
- Mitigation hooks: uses `CALL_DEPTH_ACCOUNT`, `ANNOTATE_NOENDBR`, retpoline-safe returns, and alternative sequences for call-depth / straight-line-speculation handling.
- Integration role: exact byte layout is copied into allocated trampolines by `ftrace.c`; labels such as `ftrace_caller_op_ptr`, `ftrace_regs_caller_jmp`, and `_end` markers are ABI-like contracts with the C side.
- Risk/study note: any layout change here can silently break runtime-generated trampolines; comments explicitly warn that the copied region is fragile.
