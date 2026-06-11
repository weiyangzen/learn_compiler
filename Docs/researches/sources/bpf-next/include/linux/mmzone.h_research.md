# Research: sources/bpf-next/include/linux/mmzone.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mmzone.h`
- Core VM zoning header for the buddy allocator, LRU/reclaim, NUMA accounting, sparsemem, memory hotplug, and page-flag layout. It defines the public shape of `zone`, `pglist_data`, `lruvec`, `free_area`, per-CPU page caches, zonelists, and sparse memory metadata.
- Important configuration pivots: `MAX_PAGE_ORDER`, `PAGE_BLOCK_MAX_ORDER`, `MAX_FOLIO_ORDER`, `CONFIG_LRU_GEN`, `CONFIG_NUMA`, `CONFIG_SPARSEMEM`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_CMA`, `CONFIG_ZONE_DEVICE`, `CONFIG_TRANSPARENT_HUGEPAGE`. Many enums here are ABI-like for `/proc/vmstat` and flag packing.
- Integration role: allocator/reclaim code in `mm/` depends on these layouts and helper inlines (`zone_managed_pages()`, `page_zonenum()`, zonelist iterators, `pfn_valid()`, watermark helpers). Page-flag bit offsets (`ZONES_PGOFF`, `LRU_GEN_PGOFF`, etc.) tie directly to `struct page`/`folio` encoding.
- Risks/study notes: heavy “must stay in sync” contracts with other MM code; many fields have strict locking/RCU rules documented inline. Sparsemem and LRU-gen sections are especially easy to break because they mix config-dependent layout, bit-packing, and hotplug/RCU semantics.
