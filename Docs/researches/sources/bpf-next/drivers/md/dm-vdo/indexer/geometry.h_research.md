# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/geometry.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/geometry.h`
Purpose: declares the `index_geometry` structure and geometry-related constants/helpers. Important symbols: derived fields such as `records_per_*`, `delta_lists_per_chapter`, `chapter_payload_bits`, defaults for page/chapter sizing, and inline predicates `uds_is_reduced_index_geometry()` / `uds_is_sparse_index_geometry()`. Dependencies/integration: central shared shape/config header for the whole indexer subsystem. Risks/study notes: many fields are duplicated derived values for convenience, so callers should treat `uds_make_index_geometry()` as the source of truth instead of recalculating piecemeal.
