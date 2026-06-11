# Research: sources/bpf-next/arch/s390/include/asm/spinlock_types.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/spinlock_types.h`
Defines the raw lock storage types: `arch_spinlock_t { int lock; }` and `arch_rwlock_t { int cnts; arch_spinlock_t wait; }`. This is small but important because the algorithm in `spinlock.h` depends on exact integer layouts and zero-initialized unlocked states.
