# Research: sources/bpf-next/arch/parisc/kernel/cache.c

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/cache.c`
Purpose: main PA-RISC cache/TLB management implementation, including coherency handling, cache flush policies, vmap flushing, and `cacheflush` syscall.

Important symbols/configuration:
- Global state: `split_tlb`, `dcache_stride`, `icache_stride`, `cache_info`, optional `btlb_info`, static keys `parisc_has_*`.
- `parisc_cache_init()` queries firmware cache info, detects split TLBs, computes flush strides, warns about unsupported aliasing mode.
- `disable_sr_hashing()` selects instruction sequence by CPU type and verifies space-ID hashing disabled via PDC.
- `__flush_cache_page()` flushes TLB first, then D-cache and optionally I-cache for executable mappings.
- `flush_dcache_folio()` handles mapping-aware alias-safe flushing and logs inequivalent aliases for shared mappings.
- Threshold logic:
  - `parisc_cache_flush_threshold` defaults to heuristic based on D-cache size and CPU count.
  - `parisc_tlb_flush_threshold` computed from measured or heuristic timings.
- Implements MM flush APIs: `flush_cache_mm`, `flush_cache_range`, `flush_cache_page`, `flush_cache_vmap`, `flush_cache_vunmap`, kernel vmap range helpers.
- `__flush_tlb_range()` uses full flush above threshold, else broadcasts per-page `pdtlb`/`pitlb`.
- `SYSCALL_DEFINE3(cacheflush)` flushes user D/I cache lines via inline asm loops and exception tables.

Dependencies/integration:
- Central integration point with firmware (`pdc_cache_info`, capabilities), MM (`vma`, `folio`, PTE walking), TLB routines, assembly helpers in `pacache.S`, static keys, SMP IPI helpers, and UAPI `cachectl` flags.

Risks/study notes:
- Many paths are guarded by `parisc_requires_coherency()`; aliasing vs coherent-cache machines behave differently.
- Several operations warn or degrade when IRQs are disabled on SMP, showing hard constraints around broadcast flushes.
- Some helper comments explicitly note inability to safely handle certain vmalloc/vmap physical-address recovery cases.
- `CONFIG_FLUSH_PAGE_ACCESSED` is disabled with a comment about possible random segfault risk.
