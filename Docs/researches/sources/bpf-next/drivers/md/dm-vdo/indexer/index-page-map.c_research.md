# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index-page-map.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index-page-map.c`
- Purpose: implements the in-memory and serialized “chapter,index-page -> highest delta-list” map used to locate likely index pages quickly. Core routines are `uds_update_index_page_map()`, `uds_find_index_page_number()`, `uds_get_list_number_bounds()`, and save/load helpers.
- Dependencies and integration: depends on `index_geometry`, hash-to-delta-list mapping from `hash-utils`, buffered I/O, and numeric encoding. Serialized format is `PAGE_MAP_MAGIC` + `last_update` + packed `u16` entries.
- Risks/study notes: only `index_pages_per_chapter - 1` entries are stored per chapter, so the final page is implicit from geometry; correctness relies on monotone page boundaries written by rebuild/save logic. Entry storage is `u16`, so geometry must keep delta-list upper bounds within 16 bits.
