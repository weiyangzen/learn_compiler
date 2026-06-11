# Research: sources/bpf-next/arch/x86/include/asm/qspinlock.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/qspinlock.h`
- x86 queued spinlock frontend. Adds `_Q_PENDING_LOOPS`, defines `queued_fetch_set_pending_acquire()` via `GEN_BINARY_RMWcc`, and then includes the generic qspinlock implementation.
- Depends on jump labels, cpufeatures, paravirt, and `rmwcc.h`; integration is core locking. Risk is atomic instruction semantics and config interaction with paravirt; the pending-bit acquire path is a hot-path correctness/performance point.
