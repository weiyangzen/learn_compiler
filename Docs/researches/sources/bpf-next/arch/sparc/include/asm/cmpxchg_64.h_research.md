# Research: sources/bpf-next/arch/sparc/include/asm/cmpxchg_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/cmpxchg_64.h`
Purpose: SPARC64 native CAS/CASX-based xchg and cmpxchg. Important symbols: `__cmpxchg_u32/u64/u8`, `xchg16/xchg32/xchg64`, `arch_xchg`, `arch_cmpxchg`, local variants. Dependencies: inline SPARC64 CAS instructions, generic local cmpxchg for odd sizes. Integration role: core primitive underpinning atomics, futexes, and locking. Risks/study notes: 8- and 16-bit ops are synthesized via 32-bit CAS on aligned words with big-endian bit shifts; subtle alignment/endianness reasoning is central.
