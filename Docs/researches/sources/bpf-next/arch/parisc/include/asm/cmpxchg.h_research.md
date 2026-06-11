# Research: sources/bpf-next/arch/parisc/include/asm/cmpxchg.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/cmpxchg.h`
Front-end macros for `xchg`/`cmpxchg` that dispatch by operand size to lib routines (`__xchg8/32/64`, `__cmpxchg_u8/u16/u32/u64`) and expose local variants. It integrates with atomics, futexes, and lock code; unsupported sizes intentionally fail late, so type/size discipline is important.
