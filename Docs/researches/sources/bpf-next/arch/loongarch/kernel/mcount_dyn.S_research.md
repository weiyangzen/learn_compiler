# Research: sources/bpf-next/arch/loongarch/kernel/mcount_dyn.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/mcount_dyn.S`
Purpose: dynamic-ftrace runtime trampolines for patchable function entry, optional regs collection, graph tracing, and direct-call trampolines. Important symbols are `ftrace_stub`, `ftrace_common`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_graph_caller`, `return_to_handler`, and `ftrace_stub_direct_tramp`; macro `ftrace_regs_entry` synthesizes a pt_regs-like frame. Dependencies include the patch protocol described in comments, ftrace C callbacks, and stackframe/PT layout. Integration role: assembly trampoline endpoint for `bl` patches emitted/managed by `ftrace_dyn.c` and module PLTs. Risks/study notes: `PT_R13` is repurposed as a direct-call flag slot; restore path intentionally does not restore T/S regs beyond what the ABI/callers guarantee, so any calling convention drift would be dangerous.
