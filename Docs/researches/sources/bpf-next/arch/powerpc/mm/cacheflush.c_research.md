# Research: sources/bpf-next/arch/powerpc/mm/cacheflush.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/cacheflush.c`
- Purpose: generic PowerPC I-cache/D-cache maintenance helpers for executable memory, user page setup, and folio/page flushes.
- Important symbols/config: `flush_icache_range()`, `flush_dcache_icache_folio()`, `flush_icache_user_page()`, `clear_user_page()`, `copy_user_page()`, plus coherent-icache fast path `flush_coherent_icache()`.
- Dependencies/integration: uses CPU feature checks, cache geometry helpers, highmem mapping, and low-level `icbi/dcbst` sequences. Called after text patching/JIT/module writes and page population.
- Risks: correctness is architecture- and MMU-type-sensitive; 44x and highmem paths are intentionally special. Missing flushes become execute-after-write bugs, but over-flushing mainly costs performance.
- Study notes: the main branch point is “coherent icache vs manual clean+invalidate”; then separate highmem/phys-address handling for full-page flushes.
