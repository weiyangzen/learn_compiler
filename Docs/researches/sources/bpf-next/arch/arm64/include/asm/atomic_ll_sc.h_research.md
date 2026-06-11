# Research: sources/bpf-next/arch/arm64/include/asm/atomic_ll_sc.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/atomic_ll_sc.h`
- Purpose: fallback LL/SC implementation of arm64 atomic ops and cmpxchg, used when LSE is unavailable or not selected.
- Important symbols: macro families `ATOMIC_OP`, `ATOMIC_FETCH_OP`, `ATOMIC64_*`, `__ll_sc_atomic64_dec_if_positive`, `__ll_sc__cmpxchg_case_*`, `__ll_sc__cmpxchg128*`. Dependencies include inline asm constraints, acquire/release/dmb variants, and `u128` helpers. Risks/study notes: correctness depends on exclusive-load/store retry loops and exact memory-order suffix placement; comments note constraint quirks and assembler alias issues (`bic` immediate), which are important when modifying these macros.
