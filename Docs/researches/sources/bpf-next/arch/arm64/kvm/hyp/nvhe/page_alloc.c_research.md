# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/page_alloc.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/page_alloc.c`
- Purpose: buddy-style page allocator for hyp memory pools using `struct hyp_page` metadata stored in hyp vmemmap.
- Important symbols/config: `hyp_alloc_pages()`, `hyp_put_page()`, `hyp_get_page()`, `hyp_split_page()`, `hyp_pool_init()`; internal helpers manage buddy lookup/coalescing and reuse page contents as list nodes.
- Dependencies/integration: used by stage-1 and stage-2 page-table allocators, memcache refill, setup, and VM teardown. Assumes `hyp_page` metadata and `hyp_virt_to_page()`/`hyp_page_to_virt()` are valid.
- Risks/study notes: free-list node storage inside freed pages means pages must be zeroed on attach/extract; refcount changes and buddy tree edits are lock-coupled; external pages can be inserted without coalescing if outside pool range.
