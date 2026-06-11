# Research: sources/bpf-next/arch/hexagon/include/asm/cmpxchg.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/cmpxchg.h`
Implements `arch_xchg` and `arch_cmpxchg` for 32-bit words using `memw_locked`. It explicitly traps if used on unsupported sizes. This underpins spinlocks, atomics, and futexes; risk is narrow size support.
