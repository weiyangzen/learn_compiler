# Research: sources/bpf-next/arch/arm/mm/flush.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/flush.c`
Purpose: generic ARM cache/TLB coherence helpers for user mappings, ptrace writes, folio flushing, anonymous-page flushing, and optional heavy memory barriers. Important symbols/config: VIPT/VIVT split helpers `flush_pfn_alias()`/`flush_icache_alias()`, `flush_cache_*()` variants, ptrace helpers `copy_to_user_page()` and `flush_uprobe_xol_access()`, `__flush_dcache_folio()`, `flush_dcache_folio()`, `__sync_icache_dcache()`, and optional `arm_heavy_mb()` under `CONFIG_ARM_HEAVY_MB`. Integration/risk/study notes: this file ties together cache-type probes, top-level scratch mappings, SMP broadcast behavior, and folio flags; main risks are lazy `PG_dcache_clean` tracking and the many cache-model-specific branches, especially for aliasing VIPT and VIVT behavior.
