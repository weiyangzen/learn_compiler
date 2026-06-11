# Research: sources/bpf-next/rust/helpers/drm.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/drm.c`
Purpose: Optional helpers for DRM GEM and shmem GEM operations.

Important symbols/configuration: `rust_helper_drm_gem_object_get/put`, `drm_vma_node_offset_addr`, and shmem GEM helpers gated by `CONFIG_DRM_GEM_SHMEM_HELPER`, all under `CONFIG_DRM`.

Dependencies/integration: Supports Rust DRM driver work; wraps refcount, mmap, sg-table, vmap/vunmap, print-info operations.

Risks: Strong config dependence and object-lifetime sensitivity. GEM/shmem helpers imply memory-management and mmap ABI obligations.

Study notes: Read together with `bindings_helper.h` DRM includes; this is the callable part of that surface.
