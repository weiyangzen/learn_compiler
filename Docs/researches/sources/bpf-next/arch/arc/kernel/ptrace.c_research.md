# Research: sources/bpf-next/arch/arc/kernel/ptrace.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/ptrace.c`
ARC ptrace/regset support defines register name-offset tables, `user_regset` get/set handlers for common and ARCv2-specific registers, thread-area access, syscall trace hooks, and helpers to query kernel stack/register metadata. It depends on `task_pt_regs()`, saved callee regs in `thread.callee_reg`, and tracepoint infrastructure. Integration role is debugger/ptracer ABI and syscall tracing. Risk: regset layouts are ABI-facing; this code also casts away constness around register writes and assumes saved callee-register storage exists when inspected.
