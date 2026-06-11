# Research: sources/bpf-next/arch/loongarch/kernel/switch.S

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/switch.S`
- Assembly context switch routine `__switch_to()` saves/restores kernel non-scratch state between tasks.
- It stores current `PRMD`, scheduler return metadata (`THREAD_SCHED_RA`, `THREAD_SCHED_CFA`), saves callee-preserved CPU state via `cpu_save_nonscratch`, then restores the next task with `cpu_restore_nonscratch`.
- On non-SMP stack protector builds it refreshes `__stack_chk_guard` from the next task’s canary slot.
- It also recomputes the saved stack pointer using `_THREAD_SIZE` and `set_saved_sp`, then restores the next task’s `THREAD_CSRPRMD`.
- ABI relevance: offsets from `asm-offsets.h` and `TASK_STRUCT_OFFSET` must stay synchronized with C thread/task layout.
