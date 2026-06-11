# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/chapter-index.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/chapter-index.h`
Purpose: declares the open chapter index wrapper and chapter-page helper APIs. Important symbols: `NO_CHAPTER_INDEX_ENTRY`, `struct open_chapter_index`, and creation/reset/insert/pack/validate/search prototypes. Dependencies/integration: couples `delta-index.h` with `geometry.h` for chapter-local indexing. Risks/study notes: `memory_size` is recorded for sizing/accounting, and the API cleanly separates mutable open-chapter state from immutable page views.
