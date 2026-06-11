# Research: sources/bpf-next/mm/vma_init.c

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/vma_init.c`
- Purpose: allocation, duplication, and destruction of `struct vm_area_struct`, shared between MMU and NOMMU builds.
- Important symbols: `vma_state_init()` creates the `vm_area_struct` slab cache with freeptr metadata and `SLAB_TYPESAFE_BY_RCU`; `vm_area_alloc()` allocates and calls `vma_init()`; `vm_area_dup()` copies a VMA then reinitializes lock/list/name/NUMA state; `vm_area_free()` releases NUMA state, anon name, optional PFN tracking, then frees to cache.
- Configuration: optional `__HAVE_PFNMAP_TRACKING` duplication/release path keeps PFN map tracking context reference-counted; non-MMU, NUMA, swap, and anon-name fields are copied only when configured.
- Dependencies/integration: this is the ownership point for the VMA slab cache used by `vma.c`, exec setup, mmap insertion, VMA splitting, and mremap copying. Duplication relies on callers having exclusive writer access to mutable source fields.
- Risks: `vm_area_init_from()` performs a shallow structural copy for many fields, so `vm_area_dup()` must immediately reinitialize lock/list state and duplicate tracked subobjects correctly. PFN tracking duplication intentionally refuses refcount overflow rather than trying to deep-copy context.
- Study notes: this file defines the mechanical VMA object lifecycle; policy/merge/accounting behavior lives elsewhere.
