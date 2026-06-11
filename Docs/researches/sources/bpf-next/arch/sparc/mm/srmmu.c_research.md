# Research: sources/bpf-next/arch/sparc/mm/srmmu.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/srmmu.c`
Purpose: core 32-bit SPARC SRMMU management, spanning nocache pool allocation, page-table skeleton creation, PROM mapping inheritance, MMU context allocation/switching, I/O mappings, and CPU-specific cache/TLB backend selection. Important symbols: `srmmu_nocache_*`, `__srmmu_get_nocache()`, `pte_alloc_one()/pte_free()`, context lists (`ctx_free/ctx_used`), `switch_mm()`, `srmmu_paging_init()`, per-chip init/poke functions (`init_*`, `poke_*`), and exported `sparc32_cachetlb_ops`. Dependencies/integration: tightly coupled to PROM memory discovery (`sp_banks`, `prom_*`), SRMMU accessors/assembly backends, Linux MM core (`init_mm`, `bootmem_init`, page table ctor/dtor), and SMP cross-call cache/TLB wrappers. Risks/study notes: many hardware-quirk branches and runtime-selected semantics; nocache allocator invariants are strict and enforced with `BUG()`, context eviction flushes live address spaces, and correctness depends on matching chip-specific assembly flush routines and PROM-derived MMU properties.
