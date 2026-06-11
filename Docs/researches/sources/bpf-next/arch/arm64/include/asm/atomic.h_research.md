# Research: sources/bpf-next/arch/arm64/include/asm/atomic.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/atomic.h`
- Purpose: top-level arm64 atomic API definitions mapping generic atomic operations onto LSE-or-LL/SC backends.
- Important symbols: generated `arch_atomic*` and `arch_atomic64*` ops/fetch-return variants, `arch_atomic64_dec_if_positive`, and read/set macros. Dependencies include `asm/lse.h`, `asm/cmpxchg.h`, and barriers. Study note: actual implementation choice is hidden behind `__lse_ll_sc_body`, so this header is the public inline façade.
