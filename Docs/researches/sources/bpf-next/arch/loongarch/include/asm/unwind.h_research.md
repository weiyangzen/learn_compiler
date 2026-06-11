# Research: sources/bpf-next/arch/loongarch/include/asm/unwind.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/unwind.h`
- Purpose/keys: unwind-state structure, unwinder type enum, start/next/get-return APIs, graph-tracing integration, and `__unwind_start()` bootstrap logic for current/remote task or pt_regs contexts.
- Deps/role: shared by guess/prologue/ORC unwinders and stacktrace consumers.
- Risks/notes: remote-task initialization uses saved scheduler RA/CFA, not live pt_regs; correctness depends on stack classification and ftrace graph return-address rewriting.
