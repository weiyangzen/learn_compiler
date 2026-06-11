# Research: sources/bpf-next/include/drm/drm_prime.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_prime.h`
Purpose: PRIME dma-buf import/export API for GEM objects. Important symbols: per-file cache struct `drm_prime_file_private`; fd/handle conversion helpers; export hooks (`drm_gem_dmabuf_export`, map/vmap/mmap helpers); import hooks (`drm_gem_prime_import[_dev]`); sg/page/dma-address conversion helpers. Dependencies: dma-buf, scatterlist, iosys_map, GEM, DRM file objects, device attach paths. Integration role: sits at the cross-driver/shared-buffer boundary and translates GEM objects into dma-bufs and back; risks are attachment/mapping lifetime, cache coherence, and correct sg-table interpretation. Study notes: pair with driver GEM PRIME callbacks and dma-buf ops.
