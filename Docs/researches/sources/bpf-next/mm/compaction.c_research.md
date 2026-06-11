# Research: sources/bpf-next/mm/compaction.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/compaction.c`
- Purpose: page compaction engine for reducing fragmentation, with code paths shared by generic compaction and CMA contiguous allocation support.
- Important symbols/config: `isolate_freepages_range()` is exported-style infrastructure CMA relies on for strict free-range isolation; migration/free scanners are implemented by `isolate_migratepages_block()`, `isolate_freepages_block()`, `compact_zone()`, `try_to_compact_pages()`, and background thread `kcompactd()`. Key policy knobs include `sysctl_compaction_proactiveness`, `sysctl_extfrag_threshold`, `compact_unevictable_allowed`.
- Dependencies: migration, LRU isolation, pageblock skip hints, tracepoints, sysctl/sysfs, NUMA/node state, and under `CONFIG_CMA` fallback/compatibility with `MIGRATE_CMA` pageblocks.
- Integration role: supplies the heavy lifting for CMA’s `alloc_contig_frozen_range()` path by isolating/migrating pages and ensuring strict free-page extraction from PFN ranges; also manages system-wide proactive and direct compaction.
- Risks: logic is highly stateful and concurrency-sensitive around `zone->lock`, lru locks, skip hints, deferred compaction counters, and async-vs-sync behavior. CMA-relevant strict isolation returns zero on any hole/non-free page, so contiguity requests can fail for small irregularities.
- Study notes: the visible CMA hooks are not a separate subsystem; they are embedded in generic compaction through `CONFIG_CMA`, `ALLOC_CMA`, `MIGRATE_CMA`, and strict page isolation semantics.
