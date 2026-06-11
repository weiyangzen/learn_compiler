# Research: sources/bpf-next/arch/alpha/include/asm/thread_info.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/thread_info.h`
Purpose: Alpha `thread_info` layout, low-level thread flags, unaligned-access policy bits, and lazy FPU save hook. Key symbols: `struct thread_info`, `INIT_THREAD_INFO`, `current_thread_info()`, `THREAD_SIZE`, `TIF_*`, `TS_*`, `save_fpu()`. Depends on `pcb_struct`, `task_struct`, and uaccess/sysinfo definitions. Role: central per-thread low-level state shared by assembly, syscall entry, scheduling, and FPU code. Risks/study: flag bit placement is constrained by assembly/immediate-mask use; `thread_info` is the real owner of saved FP state.
