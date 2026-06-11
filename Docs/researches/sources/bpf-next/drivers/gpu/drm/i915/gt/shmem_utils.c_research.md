# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/shmem_utils.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shmem_utils.c`
- Purpose/integration: Shared-memory helpers for creating anonymous shmem files from raw data or GEM objects and for reading/writing/mapping them page-by-page.
- Key symbols/deps/risks: `shmem_create_from_data()`, `shmem_create_from_object()`, `shmem_pin_map()`, `shmem_unpin_map()`, `shmem_read_to_iosys_map()`, `shmem_read()`, and `shmem_write()` bridge shmem, GEM objects, and `iosys_map`. The implementation depends on shmem page lookup, `vmap()`, local kmap, and GEM CPU mappings; callers must handle `NULL` from `shmem_pin_map()` instead of `ERR_PTR`, and large-object copies/mappings are eager rather than streaming.
