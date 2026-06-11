# Research: sources/bpf-next/arch/microblaze/include/asm/thread_info.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/thread_info.h`
Purpose: per-thread low-level state and flag definitions. It sets 8 KiB thread stack sizing, defines `struct cpu_context` and `struct thread_info`, provides `current_thread_info()`, and enumerates `TIF_*`/`_TIF_*` work flags for syscall return and signal/resched handling. Integration role is entry.S/scheduler contract.
