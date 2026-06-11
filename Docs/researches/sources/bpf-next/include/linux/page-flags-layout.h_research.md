# Research: sources/bpf-next/include/linux/page-flags-layout.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page-flags-layout.h`
- Compile-time layout math for `page->flags` high-bit fields.
- Important symbols/config: derives `ZONES_SHIFT/WIDTH`, `SECTIONS_WIDTH`, `NODES_WIDTH`, `KASAN_TAG_WIDTH`, `LAST_CPUPID_*`, `LRU_REFS_WIDTH`, `NR_NON_PAGEFLAG_BITS`, and `NR_UNUSED_PAGEFLAG_BITS`, with hard `#error` guards when flags do not fit.
- Dependencies/integration: depends on zone count, sparsemem mode, NUMA, KASAN, and page flag counts from generated bounds and memory config headers.
- Risks/study notes: this file is pure layout policy; many other MM headers assume these widths are correct. The `NODE_NOT_IN_PAGE_FLAGS` and `LAST_CPUPID_NOT_IN_PAGE_FLAGS` macros signal structural fallback paths elsewhere.
