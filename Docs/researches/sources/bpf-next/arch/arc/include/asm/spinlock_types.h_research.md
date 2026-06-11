# Research: sources/bpf-next/arch/arc/include/asm/spinlock_types.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/spinlock_types.h`
Defines `arch_spinlock_t` and `arch_rwlock_t` layouts and unlocked/locked constants. The rwlock uses a decrementing reader count from `0x01000000` and an optional embedded mutex for non-LLSC builds. Integration role is the shared lock ABI between C and asm.
