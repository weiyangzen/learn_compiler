# Research: sources/bpf-next/arch/powerpc/kernel/stacktrace.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/stacktrace.c`
- Purpose: arch stack walking and reliable-stack validation for PowerPC, plus cross-CPU NMI backtrace triggering on supported 64-bit systems.
- Important symbols/config: `arch_stack_walk()`, `arch_stack_walk_reliable()`, `arch_trigger_cpumask_backtrace()`, `handle_backtrace_ipi()`, `raise_backtrace_ipi()`.
- Dependencies: `validate_sp()`, task stack layout constants (`STACK_FRAME_*`), `ftrace_graph_ret_addr()`, `arch_rethook_trampoline`, PACA accessors, and `smp_send_safe_nmi_ipi()` when `CONFIG_PPC_BOOK3S_64 && CONFIG_NMI_IPI`.
- Integration role: provides the architecture implementation behind generic stacktrace/reporting code, and the reliable variant used where unwinder guarantees matter.
- Risks: “reliable” walking rejects exception frames, odd SP alignment, invalid backlinks, non-kernel text LRs, and rethook frames; if stack metadata conventions change, this code can silently misclassify traces.
- Study notes: the reliable walker is conservative by design. The NMI backtrace path falls back to inspecting `paca->saved_r1` if a CPU does not respond.
