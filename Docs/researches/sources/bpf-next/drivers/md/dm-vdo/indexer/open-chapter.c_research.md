# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/open-chapter.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/open-chapter.c`
- Purpose: manages the in-memory newest chapter per zone, including hashed lookup, insert/update, tombstoned delete, chapter close materialization, and save/load of the open chapter image.
- Dependencies and integration: relies on geometry sizing, name hashing, `open_chapter_index`, and volume writes. Major routines are `uds_make_open_chapter()`, `uds_put_open_chapter()`, `uds_close_open_chapter()`, `uds_save_open_chapter()`, and `uds_load_open_chapter()`.
- Risks/study notes: records are 1-based and tombstones are overlaid on slot metadata, which is subtle but central to probe/delete behavior. Save/load re-interleaves records across possibly different zone counts and may discard overflow-on-reload records; study `fill_delta_chapter_index()` and `load_version20()` for that reshaping logic.
