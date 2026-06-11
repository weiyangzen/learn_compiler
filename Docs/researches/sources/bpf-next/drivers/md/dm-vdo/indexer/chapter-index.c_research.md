# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/chapter-index.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/chapter-index.c`
Purpose: mutable and immutable chapter-index operations built on the delta-index abstraction. Important symbols: `uds_make_open_chapter_index()`, `uds_put_open_chapter_index_record()`, `uds_pack_open_chapter_index_page()`, `uds_initialize_chapter_index_page()`, `uds_validate_chapter_index_page()`, `uds_search_chapter_index_page()`. Dependencies/integration: depends on index geometry, hash extraction, delta-index mutation/packing/search APIs; it is the per-chapter dedupe lookup structure layered above generic delta lists. Risks/study notes: page packing may deliberately remove entries to fit the last page and logs warnings when that happens; duplicate non-collision appearance in a chapter is asserted as bad state, and rebuild validation treats some malformed pages as expected during partially written volumes.
