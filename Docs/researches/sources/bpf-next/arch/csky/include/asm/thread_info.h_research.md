# Research: sources/bpf-next/arch/csky/include/asm/thread_info.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/thread_info.h`
Defines `struct thread_info`, initialization, saved-register extraction, current-thread-info derivation from `sp`, and all thread-info flag bits. Important fields are `flags`, `preempt_count`, `tp_value`, `regs`, and `cpu`; important masks are `_TIF_WORK_MASK` and `_TIF_SYSCALL_WORK`. This is central to entry/exit, TLS, preemption, signal delivery, and SMP bookkeeping; risk is heavy assembly coupling to field offsets and bit assignments.
