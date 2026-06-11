# Research: sources/bpf-next/arch/sparc/kernel/stacktrace.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/stacktrace.c`
- Purpose: kernel stack walker for current or foreign tasks on SPARC, with optional scheduler-frame skipping.
- Important symbols: `__save_stack_trace()`, `save_stack_trace()`, `save_stack_trace_tsk()`, `kstack_valid()`, `kstack_is_trap_frame()`, `TSTATE_PRIV`, `STACK_BIAS`.
- Dependencies: SPARC stack-frame layout (`sparc_stackf`, `pt_regs`), thread-info `ksp`, scheduler symbol filtering, and optional function-graph tracer recovery via `return_to_handler`.
- Integration/risk/study: trap frames stop unwinding at user mode; foreign-task traces use saved `ksp`; function-graph mode synthesizes traced return PCs, so trace consumers must understand duplicated/adjusted frames.
