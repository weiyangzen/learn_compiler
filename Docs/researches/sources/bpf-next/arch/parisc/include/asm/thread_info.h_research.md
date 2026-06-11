# Research: sources/bpf-next/arch/parisc/include/asm/thread_info.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/thread_info.h`
Purpose: defines minimal PA-RISC `thread_info`, stack sizing, and thread-flag bit assignments.

Important symbols/configuration:
- `struct thread_info` has `flags`, `preempt_count`, and `cpu` under `CONFIG_SMP`.
- `THREAD_SIZE_ORDER` differs with `CONFIG_IRQSTACKS`.
- Flag bits include syscall tracing, signal pending, resched, compat, seccomp, single/block step.
- `_TIF_USER_WORK_MASK` and `_TIF_SYSCALL_TRACE_MASK` aggregate hot-path checks.
- `is_32bit_task()` depends on `CONFIG_64BIT` and `CONFIG_COMPAT`.

Dependencies/integration:
- Used heavily by assembly entry/return paths and scheduler/preemption code.

Risks/study notes:
- Bit numbers are consumed by assembly; `asm-offsets.c` converts some to PA bitmap numbering.
- Stack size changes have wide fallout, called out explicitly in comments.
