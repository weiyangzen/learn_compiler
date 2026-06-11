# Research: sources/bpf-next/arch/sparc/mm/tsb.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/tsb.c`
Purpose: sparc64 translation-storage-buffer management: flushing, sizing, allocation, growth, and per-mm TSB context setup. Important symbols: `flush_tsb_kernel_range`, `flush_tsb_user[_page]`, `setup_tsb_params()`, `pgtable_cache_init()`, `tsb_grow()`, `init_new_context()`, `destroy_context()`. Dependencies/integration: tied to MMU context fields (`tsb_block`, hypervisor descriptors, ADI tag storage), kmem caches for physically contiguous TSB allocations, TLB type (`spitfire/cheetah_plus/hypervisor`), and SMP sync (`smp_tsb_sync`). Risks/study notes: TSB growth has tricky lock-and-copy semantics with concurrent fault handlers; allocation fallback changes behavior under memory pressure by disabling further growth, and context teardown also frees ADI tag storage.
