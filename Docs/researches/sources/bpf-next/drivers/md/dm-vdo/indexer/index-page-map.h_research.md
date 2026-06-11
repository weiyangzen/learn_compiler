# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index-page-map.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index-page-map.h`
- Purpose: declares the page-map object and persistence/query/update API.
- Important symbols: `struct index_page_map` stores `geometry`, `last_update`, `entries_per_chapter`, and `u16 *entries`; exported helpers cover create/free, save/load, update, lookup, bounds, and serialized size.
- Integration/risk: consumers assume geometry is stable for the life of the map; the header exposes enough structure that misuse of chapter/page indices would bypass internal validation.
