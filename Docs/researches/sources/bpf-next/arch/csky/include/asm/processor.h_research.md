# Research: sources/bpf-next/arch/csky/include/asm/processor.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/processor.h`
Defines core task/thread CPU state and process-address-space limits. Important symbols are `TASK_SIZE`, `TASK_UNMAPPED_BASE`, `struct thread_struct`, `INIT_THREAD`, `start_thread`, `task_pt_regs`, and `current_stack_pointer`; it depends on ptrace/register ABI headers and optional FPU ABI. It underpins fork/exec/context-switch code in `process.c`, `entry.S`, and `switch_to.h`; risk is ABI-specific register conventions in `start_thread` and stack-frame layout coupling with assembly.
