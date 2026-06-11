# Research: sources/bpf-next/include/drm/drm_vma_manager.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_vma_manager.h`
Purpose: fake-offset VMA manager for mmap-able DRM objects. Important symbols: file offset space macros (`DRM_FILE_PAGE_OFFSET_*`), `drm_vma_offset_manager`, `drm_vma_offset_node`, lookup/add/remove APIs, allow/revoke access APIs, lookup lock helpers, node reset/start/size/offset/unmap/verify helpers. Dependencies: `drm_mm`, mm/rbtree/spinlock/rwlock, DRM file objects. Integration role: manages page-based virtual offset allocation and per-file access control for GEM/TTM mmap paths; risks are lock-context rules (`lock_lookup` is atomic-context only), revocation correctness, and unmapping while nodes are concurrently removed. Study notes: the split between manager-global address space and per-node allowed-file RB trees is the key design point.
