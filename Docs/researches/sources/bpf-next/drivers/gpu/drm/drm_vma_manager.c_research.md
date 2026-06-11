# Research: sources/bpf-next/drivers/gpu/drm/drm_vma_manager.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_vma_manager.c`
- Purpose: DRM VMA offset manager for assigning mmap-visible fake offsets and enforcing per-file access control to those offsets.
- Important symbols/configuration: manager lifecycle `drm_vma_offset_manager_init()/destroy()`, lookup `drm_vma_offset_lookup_locked()`, allocation `drm_vma_offset_add()/remove()`, access control `drm_vma_node_allow()`, `allow_once()`, `revoke()`, `is_allowed()`.
- Dependencies: `drm_mm` for interval allocation, rbtrees for file access lists, manager/node rwlocks.
- Integration role: backs GEM mmap offset allocation on a DRM device address_space and mediates which `drm_file` may map which node.
- Risks: API is page-based, not byte-based; misuse of units or using multiple managers on one address_space breaks mmap teardown assumptions. `allow_once()` is not refcounted, so revoke semantics differ from `allow()`.
- Study notes: the manager lock protects allocation metadata; callers still need independent object lifetime/refcounting around lookup results.
