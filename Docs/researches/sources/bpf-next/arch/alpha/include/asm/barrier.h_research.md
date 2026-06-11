# Research: sources/bpf-next/arch/alpha/include/asm/barrier.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/barrier.h`
- Purpose: Alpha memory-barrier primitives and acquire-load override.
- Important symbols/config: `mb`, `rmb`, `wmb`, `__smp_load_acquire`, `__ASM_SMP_MB`.
- Dependencies: includes `asm-generic/barrier.h`; uses Alpha’s strong need for explicit `mb`.
- Integration role: foundational ordering layer used by atomics, bitops, cmpxchg, and generic barrier macros.
- Risks: `rmb()` being defined as full `mb()` reflects Alpha’s weak ordering; performance/correctness tradeoffs elsewhere depend on this.
- Study notes: `__smp_load_acquire` here relies on `READ_ONCE` rather than an extra instruction sequence, which is notable in combination with Alpha’s generic barrier layering.
