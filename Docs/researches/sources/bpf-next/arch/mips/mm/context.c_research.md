# Research: sources/bpf-next/arch/mips/mm/context.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/context.c`
- Purpose: ASID/MMID allocation, rollover, and context-switch programming for MIPS MMU contexts.
- Important symbols: `get_new_mmu_context()`, `check_mmu_context()`, `check_switch_mmu_context()`, `flush_context()`, `get_new_mmid()`, `mmid_init()`.
- Dependencies/integration: uses CPU feature flags for MMID vs ASID mode, per-CPU `asid_cache`, TLB flush helpers, icache flush, sibling masks, and `TLBMISS_HANDLER_SETUP_PGD`.
- Risks: concurrency is subtle. Fast path uses relaxed atomics and relies on ordered atomic RMW semantics across rollover. Bugs here would manifest as stale TLB entries or wrong address-space reuse.
- Study notes: one of the most concurrency-sensitive files in the subset.
