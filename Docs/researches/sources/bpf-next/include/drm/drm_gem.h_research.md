# Research: sources/bpf-next/include/drm/drm_gem.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_gem.h`
Defines the generic GEM object model, object function table, simple LRU helper, file-op macros for GEM drivers, and the core GEM API surface. Important symbols are `drm_gem_object`, `drm_gem_object_funcs`, reservation/mmap/import-export hooks, handle management, page helpers, LRU scan helpers, and GPUVA list support for `DRIVER_GEM_GPUVA`. Dependencies include dma-buf, dma-resv, VMA management, optional transparent hugepages, and DRM device/file types. This is the memory-object backbone for modern DRM drivers; major risks are lifetime/reference discipline, imported-vs-owned reservation objects, and choosing between driver-level callbacks and per-object `funcs`.
