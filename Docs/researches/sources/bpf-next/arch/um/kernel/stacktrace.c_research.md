# Research: sources/bpf-next/arch/um/kernel/stacktrace.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/stacktrace.c`
Purpose: UML stack unwinder used for saved stack traces. Important symbols: `dump_trace()`, `save_addr()`, `save_stack_trace()`, `save_stack_trace_tsk()`. Dependencies: `get_frame_pointer()`, `get_stack_pointer()`, `struct stack_frame`, `__kernel_text_address()`, and `tsk->thread.segv_regs`. Integration role: provides stack walking for diagnostics and generic stacktrace consumers. Risks/study notes: reliability is heuristic; only addresses matching a frame-pointer progression are marked reliable, and unwinding scans raw stack words until `THREAD_SIZE` boundary.
