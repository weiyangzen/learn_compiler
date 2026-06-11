# Research: sources/bpf-next/arch/arm64/include/asm/atomic_lse.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/atomic_lse.h`
Purpose: arm64 LSE-backed inline atomic primitives for `atomic_t`, `atomic64_t`, `cmpxchg`, and `cmpxchg128`. Key symbols: `ATOMIC_OP*`, `ATOMIC64_*`, `__CMPXCHG_CASE`, `__CMPXCHG128`, `__lse_atomic64_dec_if_positive`; all emit LSE instructions via `__LSE_PREAMBLE`. Depends on arch atomics/types and LSE feature plumbing; integrates as the fast-path implementation behind generic atomic APIs. Risks/study: memory-order variants are encoded in instruction suffixes/clobbers, so correctness is very suffix-sensitive; the 32-bit `__lse_atomic_sub_return##name()` macro calls unsuffixed `__lse_atomic_fetch_sub()`, which is visibly inconsistent with the other variants and worth checking closely.
