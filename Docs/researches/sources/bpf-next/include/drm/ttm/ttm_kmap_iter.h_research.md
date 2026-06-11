# Research: sources/bpf-next/include/drm/ttm/ttm_kmap_iter.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/ttm/ttm_kmap_iter.h`
Abstract interface for PAGE_SIZE-granular local mappings over TTM resources, via `ttm_kmap_iter` and `ttm_kmap_iter_ops` (`map_local`, `unmap_local`, `maps_tt`). It depends only on basic types and `iosys_map`, and integrates under memcpy/move paths that need generic page-by-page mapping; study note is that `maps_tt` distinguishes direct TT mappings from aperture-backed mappings even when both use TT memory.
