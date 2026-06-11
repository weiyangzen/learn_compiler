# Research: sources/bpf-next/arch/s390/include/asm/thread_info.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/thread_info.h`
Defines s390 thread stack sizing, `struct thread_info`, and architecture-specific TIF bits. The struct is intentionally tiny and cacheline-minded, and the TIF set shows s390-specific exit-to-user concerns like guarded storage, PER traps, and branch-predictor isolation for guests.
