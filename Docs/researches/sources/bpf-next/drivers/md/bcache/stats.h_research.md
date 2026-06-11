# Research: sources/bpf-next/drivers/md/bcache/stats.h

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/stats.h`
Purpose: declarations for accounting collectors, exported stat snapshots, and management APIs.
Important symbols/configuration: `struct cache_stat_collector`, `struct cache_stats`, `struct cache_accounting`; init/add-kobj/clear/destroy and mark helper prototypes.
Dependencies/integration: used by cache-set and cached-device initialization plus request-path accounting updates.
Risks: lifetime management matters because `cache_accounting` owns both a timer and kobjects.
Study notes: the split between atomic collector fields and exported `cache_stats` mirrors the batching/rescaling design implemented in `stats.c`.
