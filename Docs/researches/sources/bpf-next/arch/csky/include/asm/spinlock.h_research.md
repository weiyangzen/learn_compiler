# Research: sources/bpf-next/arch/csky/include/asm/spinlock.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/spinlock.h`
Selects queued spinlock/rwlock implementations and defines `smp_mb__after_spinlock()` as a full memory barrier. This simply binds the generic locking core to C-SKY barriers. Study note: ordering is intentionally strong here.
