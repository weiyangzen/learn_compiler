# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem_prime.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem_prime.c`
- Purpose: PRIME dma-buf import/export support for etnaviv GEM objects.
- Important symbols/configuration: export helpers `etnaviv_gem_prime_get_sg_table()`, `..._vmap()`, `..._pin()`, `..._unpin()`; import path `etnaviv_gem_prime_import_sg_table()`; imported-object ops `etnaviv_gem_prime_release()`, `..._vmap_impl()`, `..._mmap_obj()`.
- Dependencies: DRM PRIME helpers, dma-buf API, generic etnaviv GEM infrastructure.
- Integration role: bridges etnaviv BOs with shared dma-buf memory from other subsystems/drivers.
- Risks: imported objects use a distinct release path and do not own pinned pages; mixing imported and native semantics would be wrong. `etnaviv_gem_prime_pin()` for native BOs also ignores `etnaviv_gem_get_pages()` failures.
- Study notes: imported objects are created as private ETNA_BO_WC GEM objects, then populated from the supplied `sg_table` and page array.
