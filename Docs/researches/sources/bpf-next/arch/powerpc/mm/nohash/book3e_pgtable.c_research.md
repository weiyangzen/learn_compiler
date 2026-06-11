# Research: sources/bpf-next/arch/powerpc/mm/nohash/book3e_pgtable.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/book3e_pgtable.c`
Provides generic Book3E page-table helpers outside the hash MMU path. `vmemmap_create_mapping()` encodes Book3E page size bits directly into PTE flags for sparse vmemmap, `early_alloc_pgtable()` allocates low-memory page-table pages via memblock, `map_kernel_page()` supports both pre-slab and post-slab kernel mappings, and `__patch_exception()` rewrites exception-vector branches.

Dependencies include `memblock_alloc_try_nid()`, pagetable alloc/populate helpers, `patch_branch()`, and Book3E exception base symbols. Integration-wise this file underpins early ioremap/vmemmap construction and runtime ioremap page insertion for 64-bit Book3E nohash systems. Risks: `vmemmap_remove_mapping()` is stubbed, page-size encoding assumes supported shifts fit the PTE field, and early mapping code must preserve exact allocation/alignment semantics.
