# Research: sources/bpf-next/arch/powerpc/include/asm/atomic.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/atomic.h`
Purpose: Full implementation of PowerPC atomic and atomic64 primitives using reservation-based load/store conditional loops.

Important symbols/configuration: `arch_atomic_*`, `arch_atomic64_*`, macro generators `ATOMIC_OP*`; barrier helpers `__atomic_acquire_fence`/`__atomic_release_fence`; prefixed-instruction workarounds for `CONFIG_PPC_KERNEL_PREFIXED`; special helpers like `arch_atomic_fetch_add_unless`, `arch_atomic_dec_if_positive`, `arch_atomic64_inc_not_zero`.

Dependencies: `cmpxchg.h`, `barrier.h`, `asm-compat.h`; 64-bit half gated by `__powerpc64__`.

Integration role: Core architecture backend for Linux atomic APIs and lock-free counters.

Risks: Memory-ordering comments are important; relaxed ops rely on external acquire/release wrappers. Inline asm constraints differ for prefixed kernels and 64-bit DS-form loads/stores. There is a typo `#undef ATOPIC64_OPS` that appears harmless because the real macros are individually undefined after, but it is an indicator to review preprocessing carefully.

Study notes: Separate plain op, return-relaxed, and fetch-relaxed patterns; compare 32-bit `lwarx/stwcx.` vs 64-bit `ldarx/stdcx.` loops.
