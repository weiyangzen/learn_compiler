# Research: sources/bpf-next/arch/openrisc/kernel/stacktrace.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/stacktrace.c`
- Purpose: glue from unwinder to generic stack trace collection APIs.
- Important symbols: `save_stack_trace`, `save_stack_trace_tsk`, `save_stack_trace_regs`.
- Dependencies/integration: uses `unwind_stack`, task stack refs, `STACK_FRAME_OVERHEAD`, and `pt_regs`.
- Risks/study notes: non-current task unwinding reconstructs SP from saved kernel context frame layout, so any `copy_thread/_switch` stack layout drift breaks it.
