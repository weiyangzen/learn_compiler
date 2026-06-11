# Research: sources/bpf-next/arch/x86/include/asm/preempt.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/preempt.h`
Implements x86 preemption-count mechanics in per-CPU storage, folding `PREEMPT_NEED_RESCHED` into `__preempt_count`, plus hot-path helpers and dynamic/static-call based `preempt_schedule*` dispatch. Depends on per-CPU asm ops, RMWcc generation, and `CONFIG_PREEMPTION`/`CONFIG_PREEMPT_DYNAMIC`. Integration role: architecture-specific preemption fast path used across scheduler and interrupt return logic. Risk/study note: the inverted resched bit means “decrement to zero” is both enable-and-need-resched; misreading the encoding causes logic bugs.
