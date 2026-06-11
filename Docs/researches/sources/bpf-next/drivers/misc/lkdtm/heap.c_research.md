# Research: sources/bpf-next/drivers/misc/lkdtm/heap.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/heap.c`
- Purpose: heap/page allocator fault-injection suite covering linear overflows, use-after-free, poisoning/init-on-free/init-on-alloc, KFENCE, and slab misuse.
- Important symbols/config: caches `double_free_cache`, `a_cache`, `b_cache`; volatile `__offset` to defeat compile-time bounds reasoning; init/exit hooks `lkdtm_heap_init/exit`; category `heap_crashtypes`.
- Dependencies: slab/page allocators, `vmalloc`, `kfence` (`kfence_sample_interval`, `is_kfence_address`), scheduler/yield helpers, and LKDTM expected-config macros.
- Integration role: supplies allocator-focused crash types and per-module cache setup/teardown called from `core.c`.
- Risks: several tests rely on allocator implementation details and may produce “expected failure” logs rather than deterministic faults depending on KASAN/KFENCE/SLUB debug/init knobs; no NULL check before `free_page(p)` in `SLAB_FREE_PAGE`.
- Study notes: `KFENCE_READ_AFTER_FREE` loops until a KFENCE allocation appears or times out; `READ_AFTER_FREE` and buddy-page tests interpret changed contents as success when poisoning/init-on-free is enabled.
