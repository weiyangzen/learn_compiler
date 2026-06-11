# Research: sources/bpf-next/mm/page_isolation.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_isolation.c`
- **Purpose:** Implements pageblock isolation for memory offlining, CMA allocation, and related migration workflows.
- **Important symbols/config:** `page_is_unmovable()` classifies pages with special handling for reserved, movable zone, hugetlb/compound, buddy, HWPoison, and `PageOffline`; `set_migratetype_isolate()` and `unset_migratetype_isolate()` toggle pageblock migratetype under `zone->lock`; `isolate_single_pageblock()` handles boundary cases where a higher-order free/in-use page spans multiple pageblocks; `start_isolate_page_range()`, `undo_isolate_page_range()`, and `test_pages_isolated()` form the public range API.
- **Dependencies:** Uses buddy allocator state, pageblock migratetypes, hugepage migration support, memory hotplug semantics, CMA, page acceptance, and tracepoints from `trace/events/page_isolation.h`.
- **Integration role:** Provides the MM-side primitive that higher-level hotplug/offline/contiguous allocation code uses to stop future allocation and then verify a range has become movable/free.
- **Risks:** Movability detection is intentionally approximate and can race with LRU/movable-ops transitions; overlapping isolation attempts fail with `-EBUSY`; allocator/pcp interactions are only loosely synchronized, as comments note callers may need `drain_all_pages()` or `zone_pcp_disable()`.
- **Study notes:** The subtle logic is around pageblock boundaries: isolation cannot safely split only one half of a larger free or compound page, so the code first isolates boundary pageblocks and then validates/migrates around them.
