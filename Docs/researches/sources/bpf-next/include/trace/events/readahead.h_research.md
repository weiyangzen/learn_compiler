# Research: sources/bpf-next/include/trace/events/readahead.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/readahead.h`
Purpose: traces page-cache readahead decision-making. Important symbols/configuration: `page_cache_ra_unbounded` logs requested read/lookahead sizes, `page_cache_ra_order` logs folio-order-based tuning, and shared class `page_cache_ra_op` backs both `page_cache_sync_ra` and `page_cache_async_ra`, exposing `file_ra_state` members such as `order`, `size`, `async_size`, `ra_pages`, `mmap_miss`, and `prev_pos`. Dependencies: `linux/types.h`, `linux/tracepoint.h`, `linux/mm.h`, `linux/fs.h`, and `linux/pagemap.h`. Integration role: lets consumers correlate file/inode identity with readahead heuristics and request sizes. Risks/study notes: the header guard names are slightly inconsistent (`_TRACE_FILEMAP_H` vs `_TRACE_READAHEAD_H`), but the visible event ABI is clear and inode/device identity is the main stable key.
