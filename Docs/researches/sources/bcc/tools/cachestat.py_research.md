# Research: sources/bcc/tools/cachestat.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/cachestat.py`
Purpose: interval cache hit/miss/dirty estimator from selected page-cache-related kernel hooks.
Important symbols/config: BPF `counts` keyed by enum `NF_APCL/MPA/MBD/APD`; user space derives `total`, `misses`, `hits`, and ratio from those counters and also prints `Buffers`/`Cached` from `/proc/meminfo`.
Dependencies/integration: attaches to `filemap_add_folio` or `add_to_page_cache_lru`, `folio_mark_accessed` or `mark_page_accessed`, `mark_buffer_dirty`, plus dirtied-page fallbacks to kprobe or writeback tracepoints.
Risks/study notes: metrics are heuristic, not exact cache accounting; negative intermediate values are clamped/reset; behavior depends heavily on kernel internals and fallback availability.
