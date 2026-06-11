# Research: sources/bpf-next/arch/s390/include/asm/spinlock.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/spinlock.h`
Implements s390 spinlocks/rwlocks using lowcore lock values, atomic cmpxchg/add primitives, and alternative instructions. It exposes wait/relax hooks and fast inline lock/unlock paths; notable details are the lowcore-derived owner value and the architecture-specific unlock sequence using `mvhhi` plus optional facility 49 instruction.
