# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_gem_shmem_test.c

Source group: `group-001812-a79828006737`
Grouped report: `Docs/researches/groups/group-001812-a79828006737_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_gem_shmem_test.c`
- Purpose: KUnit coverage for shmem-backed GEM object creation, import/export, page pinning, vmap, SG-table generation, madvise, and purge behavior.
- Important symbols:
  - Action wrappers (`KUNIT_DEFINE_ACTION_WRAPPER(...)`) simplify cleanup registration for kfree, sg-table free, shmem free, and unpin.
  - `TEST_SIZE`/`TEST_BYTE` define a 1 MiB object and a memory-pattern byte for vmap verification.
  - `drm_gem_shmem_test_obj_create_private()` builds a mock DMA-BUF attachment and SG table to test PRIME import.
  - `drm_gem_shmem_test_purge()` drives the purgeable state machine through `madvise` and mapped pages.
- Dependencies/config:
  - Uses DMA-BUF, SG-table, DMA mapping, iosys_map, GEM/shmem helpers, and DRM KUnit device allocation.
  - Imports namespace `EXPORTED_FOR_KUNIT_TESTING`.
  - The init path allocates a DRM device with `DRIVER_GEM` so GEM/MM setup is present.
- Integration role:
  - Exercises the common helper implementation many DRM drivers rely on for shmem-backed GEM memory and PRIME interop.
  - Verifies internal counters (`pages_use_count`, `vmap_use_count`), presence/absence of `filp`, and SG-table ownership transitions.
- Risks/gaps:
  - No fault injection for allocation, DMA mapping, or purge failure paths.
  - Tests use a synthetic device and single-segment SG setups; cache-coherency and multi-segment real-world cases are not explored.
  - `madvise` coverage is behavioral only; no reclaim integration is exercised.
- Study notes:
  - Good reference for the distinction between normal shmem objects (`filp` present) and imported PRIME objects (`filp == NULL`, `sgt` supplied).
  - `drm_gem_shmem_get_pages_sgt()` both pins pages and caches the SG table on the object, unlike `drm_gem_shmem_get_sg_table()`.
