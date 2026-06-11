# Research: sources/bpf-next/include/linux/pgalloc_tag.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pgalloc_tag.h`
- Page-allocation tagging support for memory allocation profiling.
- Important symbols are `page_alloc_tagging_ops`, the compressed-vs-`page_ext` storage model, `pgalloc_tag_idx`, reference/index conversion helpers, page-tag get/update/clear helpers, and folio split/swap hooks.
- Dependencies include alloc-tag infrastructure, `page_ext`, static keys, modules, and page/folio internals; the whole feature is gated by `CONFIG_MEM_ALLOC_PROFILING`.
- Integration role: records an allocation codetag for pages so page-allocator consumers can be attributed in profiling/debug tooling, with either compact page-flag storage or external `page_ext` storage.
- Risks and study notes: compressed mode rewrites packed bits in `page->flags.f` using a mask/offset and cmpxchg, so correctness depends on exact bit-budgeting. Non-profiling builds turn most APIs into no-ops, so feature checks matter when reading call sites.
