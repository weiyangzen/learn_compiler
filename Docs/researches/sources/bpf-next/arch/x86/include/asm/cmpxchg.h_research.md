# Research: sources/bpf-next/arch/x86/include/asm/cmpxchg.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cmpxchg.h`
- Purpose: core x86 exchange/compare-exchange/add-exchange primitive layer for all scalar sizes.
- Important symbols: compile-time error stubs `__xchg_wrong_size` etc., size tags `__X86_CASE_*`, `__xchg_op`, `arch_xchg`, `__raw_cmpxchg`, `arch_cmpxchg`, `__raw_try_cmpxchg`, `arch_try_cmpxchg`, `xadd`.
- Dependencies/integration: foundational for atomics, locks, refcounts, and many lockless structures; includes 32/64-bit specializations.
- Risks/study notes: macros are type-generic but size-restricted; wrong-size failures are deliberate link/compile traps. Lock prefix semantics differ between operations (`xchg` is implicitly locked).
