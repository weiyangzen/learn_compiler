# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/volume-index.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/volume-index.c`
- Purpose: implements the main record-name -> virtual-chapter mapping using one or two delta-index-backed subindexes (hook/sample and non-hook), plus save/load, lazy invalid-entry flushing, sparse sampling, and per-zone chapter-window management.
- Dependencies and integration: depends heavily on `delta-index`, geometry/config, hashing helpers, and buffered I/O. Key APIs are `uds_make_volume_index()`, `uds_get_volume_index_record()`, `uds_put/remove/set_volume_index_record_*()`, `uds_lookup_volume_index_name()`, `uds_set_volume_index_open_chapter()`, and save/load helpers.
- Risks/study notes: chapter numbers exist in virtual/index/rolling forms, and many correctness checks revolve around converting between them while lazily flushing stale entries. Sparse mode splits configuration into hook/non-hook subindexes with separate delta-index memory sizing; study `compute_volume_sub_index_parameters()`, `get_volume_sub_index_record()`, and the save/load header formats (`MAGIC_START_5/6`) to understand persistence and lookup semantics.
