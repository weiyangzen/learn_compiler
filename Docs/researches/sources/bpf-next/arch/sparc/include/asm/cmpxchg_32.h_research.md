# Research: sources/bpf-next/arch/sparc/include/asm/cmpxchg_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/cmpxchg_32.h`
Purpose: SPARC32 xchg/cmpxchg definitions. Important symbols: `__arch_xchg`, `arch_xchg`, `__cmpxchg_u8/u16/u32/u64`, `arch_cmpxchg`, local variants. Dependencies: out-of-line emulation helpers in arch library, generic local cmpxchg fallback. Integration role: provides atomic exchange primitives despite lack of native CAS. Risks/study notes: comments confirm hashed-spinlock emulation for cmpxchg/atomics; not all sizes are equally supported natively, and invalid sizes intentionally fail at link time.
