# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index.c`
- Purpose: top-level UDS index orchestration across zones, request queues, chapter writer thread, sparse-cache barriers, load/save/rebuild, and request dispatch. Key internal pieces are `struct chapter_writer`, triage/index/message stages, `uds_make_index()`, `uds_save_index()`, `uds_free_index()`, and `uds_enqueue_request()`.
- Dependencies and integration: composes `index-layout`, `volume`, `volume-index`, `open-chapter`, sparse cache, and request queues. Normal requests flow through volume-index lookup, open-chapter or volume-page search, sparse-cache fallback, then possible mutation of the volume index and open chapter.
- Risks/study notes: correctness hinges on chapter skew control across zones, barrier-message ordering for sparse cache, and replay/rebuild logic after unclean shutdown. Study `search_index_zone()`, `open_next_chapter()`, `close_chapters()`, and `rebuild_index()/replay_volume()`; these are where persistence, concurrency, and recency semantics meet.
