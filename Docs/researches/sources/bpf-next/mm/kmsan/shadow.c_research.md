# Research: sources/bpf-next/mm/kmsan/shadow.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/shadow.c`
Purpose: implementation of shadow/origin address translation and metadata allocation/mapping for regular, vmalloc, module, and page-backed memory.

Important symbols/configuration:
- Metadata storage accessors:
  - `shadow_page_for(page)` / `origin_page_for(page)`
  - `shadow_ptr_for()` / `origin_ptr_for()`
  - `page_has_metadata()`, `set_no_shadow_origin_page()`
- Dummy pages: `dummy_load_page`, `dummy_store_page` for safe fallback loads/stores when metadata is absent.
- Address mapping helpers:
  - `vmalloc_meta()` maps vmalloc/module addresses into reserved KMSAN metadata ranges.
  - `kmsan_get_shadow_origin_ptr()` returns usable metadata pointers or dummy pages.
  - `kmsan_get_metadata()` is the main generic lookup.
- Page metadata operations: `kmsan_copy_page_meta()`, `kmsan_alloc_page()`, `kmsan_free_page()`.
- Vmap metadata mapping: `kmsan_vmap_pages_range_noflush()`.
- Boot-time metadata setup: `kmsan_init_alloc_meta_for_range()`, `kmsan_setup_meta()`.

Dependencies:
- Architecture helpers from `<asm/kmsan.h>`, TLB/cache flush APIs, memblock, page/virt translation, vmalloc/module layout constants, low-level `__memcpy`/`__memset`.

Integration role:
- Supplies the physical/virtual backing store for all KMSAN shadow/origin operations.
- Bridges three address classes:
  - linear/direct-mapped memory via `struct page` metadata pointers,
  - vmalloc/module ranges via fixed virtual metadata windows,
  - untracked memory via dummy pages or NULL.
- Page allocation/free hooks cooperate with allocator lifecycle to initialize or poison page contents and origins.

Risks:
- Correctness depends on every tracked page having both shadow and origin pages; partial setup returns NULL metadata.
- `kmsan_vmap_pages_range_noflush()` allocates pointer arrays and sets up parallel shadow/origin vmaps; failure can leave partial mappings if surrounding callers are wrong.
- Dummy-page fallback hides accesses to untracked memory rather than diagnosing them; this is intentional but can mask issues outside tracked ranges.
- `kmsan_alloc_page()` assumes origin pages can be bulk-filled because pages are contiguous and page-aligned.

Study notes:
- This file is the address-translation backbone of KMSAN.
- The dummy load/store page design explains how instrumentation can safely proceed even for untracked accesses without crashing or corrupting unrelated metadata.
