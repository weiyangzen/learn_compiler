# Research: sources/bpf-next/arch/arm64/mm/cache.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/cache.S`
Assembly cache-maintenance primitives for I/D cache coherence at PoU/PoC/PoP, including user mappings and IDC/DIC/DCPOP capability patching. Key exports include `caches_clean_inval_pou`, `caches_clean_inval_user_pou`, `dcache_clean/inval_*`, and `icache_inval_pou`; dependencies are alternative patching and cache-line helper macros. Risk is architecture capability-dependent control flow and user-access fixup handling in the user PoU function.
