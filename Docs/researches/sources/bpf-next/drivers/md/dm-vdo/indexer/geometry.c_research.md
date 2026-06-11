# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/geometry.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/geometry.c`
Purpose: computes and queries index volume geometry, including chapter/page counts, sparse behavior, and remapped physical chapter handling for reduced geometries. Important symbols: `uds_make_index_geometry()`, `uds_copy_index_geometry()`, `uds_map_to_physical_chapter()`, `uds_has_sparse_chapters()`, `uds_is_chapter_sparse()`, `uds_chapters_to_expire()`. Dependencies/integration: depends on delta-index page-count sizing and indexer constants; this is the canonical derivation of layout numbers used by configuration and chapter-index hashing. Risks/study notes: reduced-geometry detection is encoded indirectly (`chapters_per_volume` odd => reduced), so remap semantics are subtle; expiration logic has special cases when a remapped chapter occupies nonstandard physical space.
