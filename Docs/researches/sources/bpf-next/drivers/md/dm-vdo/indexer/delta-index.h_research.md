# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/delta-index.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/delta-index.h`
Purpose: type definitions and API surface for mutable/immutable delta indexes. Important symbols: `delta_list`, cacheline-aligned `delta_zone`, `delta_index`, `delta_index_page`, iterator/result type `delta_index_entry`, and `delta_index_stats`, plus all lifecycle/search/mutation/save/restore helpers. Dependencies/integration: shared across chapter-index, geometry sizing, and any volume-index code using the same compressed delta-list mechanism. Risks/study notes: comments precisely define allowed uses of `delta_index_entry`; many APIs only make sense on mutable indexes, and the temp-list path for immutable pages is an important distinction.
