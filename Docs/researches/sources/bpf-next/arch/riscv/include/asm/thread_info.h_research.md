# Research: sources/bpf-next/arch/riscv/include/asm/thread_info.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/thread_info.h`
Low-level per-thread metadata layout and stack sizing. It defines `THREAD_SIZE*`, `THREAD_ALIGN`, `OVERFLOW_STACK_SIZE`, `struct thread_info` fields used by entry code, `INIT_THREAD_INFO`, and RISC-V-specific TIF bits like `TIF_32BIT` and `TIF_RISCV_V_DEFER_RESTORE`. Integration role is entry/exit assembly, scheduler, and shadow call stack plumbing; risk is extreme layout sensitivity with `task_struct` offset-0 embedding.
